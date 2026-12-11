# Plan: la API de ferias autoriza con el contrato de permisos del front, respeta el municipio y toma los montos de la venta guardada

Slug: `api-sincronizacion`. Matriz completa de coherencia: `matriz-coherencia.md` en esta misma carpeta.

## Preparación (la hace quien sella, antes de lanzar al constructor)

- Worktree nuevo `/home/cesar/Dev/muni/.worktrees/api-sincronizacion-20261106`, rama
  `feature/claude-api-sincronizacion-20261106`, creada desde `feature/claude-api-formulario-sin-feria-20261106`
  (HEAD `e039252` o posterior; trae integración, forasteros y endurecimiento). `vendor/` propio (`composer install`).
- La rama `feature/claude-api-textos-notificaciones-20261106` **no** está en esa base (`git merge-base --is-ancestor b6a5f7d HEAD`
  → no). Este plan no la integra; la sección «Integración con textos y formularios-admin» dice qué cambia al integrarla.
- Fuente del contrato de permisos: `/home/cesar/Dev/muni/.worktrees/vp-permisos-20261106/app/src/lib/permisos.js`
  (sha256 `2c81ee980b2bba3a0664f48ed4b839d6711eb0a499126ea851f07eb63fa8286c`, idéntico a `functions/compartido/permisos.js`).

## Instrucciones al constructor

- PHP 8.5 en el contenedor `ferias-api-graneros-app:latest`. Para los hooks de commit, PHP 8.5 en PATH con `/tmp/php85-path`.
  Nunca `--no-verify`.
- Pest: `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sincro <rutas>`.
  Pint: `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sincro --pint`.
  PHPStan nivel 8 completo: `docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/var/www/html -w /var/www/html --entrypoint php ferias-api-graneros-app:latest -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G`.
  JS (node 22 del host): `node --test tests/js/<archivo>.test.mjs`.
- Registra CADA verificación con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-sincronizacion <N|final> [--rojo] '<cmd>'`
  (primero el rojo con `--rojo`, después el verde).
- Commits: `git add <rutas nuevas exactas>` y `git commit --only -- <rutas>`; mensajes en español, convencionales, con el
  porqué, **sin atribución a IA**. Un commit por tarea como mínimo.
- IDs de prueba legibles (el escáner de secretos del pre-push rechaza cadenas de alta entropía).
- No toques: `phpstan.neon`, `config/cors.php`, `routes/ferias.php` (ninguna ruta cambia), `tests/Feature/Ferias/RutasEstrictasTest.php`,
  `phpunit.xml`, `.env.example`, el repo del front ni el arnés de la skill.
- Ediciones de tests existentes autorizadas SOLO las que cada tarea nombra («Ajustes autorizados»). Nunca se borra ni se
  debilita una aserción; si un test existente falla por otra razón, para y repórtalo.

## Diagnóstico

Leído en `/home/cesar/Dev/muni/.worktrees/api-sinferia-20261106` (rama `feature/claude-api-formulario-sin-feria-20261106`, `e039252`).

1. **La API autoriza solo por rol; el front ya autoriza por permiso granular.**
   - Front: `vp-permisos-20261106/app/src/lib/permisos.js:18-27` (8 permisos), `:42-46` (fijos de devs/vendedor/alcalde),
     `:52-68` (acción → roles + permiso), `:70` (alias `configurar_ferias` → `gestion_ferias`), `:89-99` (admin sin lista
     = sin permisos), `:116-127` (`operaFeria` con municipio), `:131-142` (`autorizar` con motivo).
   - API: `app/Ferias/UsuarioOperativo.php:20-28,36-94` no lee `permisos`; `:101-104` `puede()` = rol.
     `config/ferias.php:33-42` (`roles_notificar_asignacion`, `roles_api`).
     `app/Http/Controllers/Auth/ApiAuthenticationController.php:92-98` emite `ferias:notify` por rol.
     `app/Http/Controllers/Ferias/InscripcionController.php:482-492` autoriza el aviso por rol.
     `app/Ferias/Panel/FuncionarioDeFeria.php:13,22,52-55,63-66` (`ROLES_RUT_COMPLETO`, `ROLES_ASIGNAN`).
     ⇒ un admin al que el panel le quitó «Registrar Ventas» sigue pidiendo el contacto del vecino y mandando el correo
     de asignación por la API.
   - Planes en curso que repiten el problema: `api-textos-notificaciones` (ya construido en `api-textos-20261106`:
     `config/ferias.php:41` `roles_configurar`, `ApiAuthenticationController.php:100`, `ConfiguracionFeriaController.php:283`)
     autoriza `ferias:configurar` por rol; `api-formularios-admin` (no construido, `plan.md:75-77,115-120`) lee `permisos`
     con `in_array` crudo y pierde el alias `configurar_ferias`.
2. **Municipio (tenant).**
   - Front: `permisos.js:110-113` `municipioDe` = `municipioId` primero, luego `tenantId`; `:123` feria sin municipio = legado,
     operable por todos. Las funciones nuevas escriben `municipioId` (`vp-permisos …/functions/src/usuarios/nucleo.js:180-181`).
   - API: `UsuarioOperativo.php:79` toma `tenantId ?? municipioId` (orden inverso); `app/Ferias/AccesoAFeria.php:33-56`
     (panel) **no mira el municipio**; `InscripcionController::notificarAsignacion` (`:426-544`) no compara el municipio
     de la feria con el del operador.
   - Producción: 5 `usuarios` y 25 `ferias` sin `tenantId` ni `municipioId` (`RUNBOOK-DESPLIEGUE.md:149-150`, bloqueante
     B4 `:184,217-225`). Con `FERIAS_TENANT_ID` definido, `UsuarioOperativo.php:81` rechaza a los 5.
3. **Montos del voucher y del correo de asignación.** `app/Ferias/Voucher/DatosVoucher.php:97,322-326` toma
   `inscripcion.puestosAsignados[].monto`; `app/Notifications/PuestoAsignado.php:71-73` imprime el total con eso. Ese
   arreglo lo escribe el navegador (`vp-venta-servidor …/GestionPuestos.jsx:2143-2150`, `precioVenta.js:330-336`) y la
   regla (`firestore.rules:1190-1194`) no valida el monto. La venta autoritativa es
   `ferias/{f}/puestos|puestos_extra/{id}.venta.montoVenta` (`vp-venta-servidor …/functions/src/venta/nucleo.js:294-309`),
   y la función `registrarVenta` no toca la inscripción. La API **no recalcula** con la matriz (bien) pero confía en una
   copia del cliente. La recaudación ya suma `venta.montoVenta` (`app/Ferias/Firebase/FirestoreRest.php:741-774`).
4. **El panel de inscritos solo acepta el ID token de Firebase** (`app/Ferias/Panel/AutorizacionDeFeria.php:46-53`), en
   contra del comentario de `routes/ferias.php:93-95` («las rutas de negocio nuevas deben usar `auth:sanctum`»), y
   `ferias:read` se emite pero ninguna ruta lo exige. El front ya tiene el intercambio (`vp-auth-exchange …/apiAuth.js:11-13,20`)
   y deja el alcance PANEL en Firebase solo porque la API no acepta el token.
5. Sin acción en este plan (detalle en la matriz): catálogo `GET /api/v1/ferias` (`ProyeccionFeriaPublica.php:54-116`) no
   expone sectores, equivalencias, `ventaServidor` ni precios; la API no escribe `historial` (`FirestoreRest.php:271` solo
   lo lista); RUT parcial idéntico (`app/Ferias/Rut.php:126` ↔ `inscritos.js:291-298`); procedencia fija «Otra Comuna»
   idéntica (`NormalizadorInscripcion.php:44` ↔ `equivalenciasProcedencia.js:11`).

### Decisiones

1. **Fuente única = `permisos.js` del front.** La API guarda un contrato JSON versionado **generado** desde ese archivo
   (`resources/contratos/permisos-ferias.json`, con sha256 de la fuente y la tabla de casos perfil × acción × contexto que
   produce el propio `autorizar()` del front). PHP lee el JSON en ejecución y reproduce la lógica; un test PHP recorre
   todos los casos y un test node regenera el JSON desde el front y lo compara byte a byte (paridad).
2. **Abilities de Sanctum por acción del contrato** (`App\Ferias\Permisos\AbilitiesFerias`):
   `ferias:read` = rol en `roles_api` (igual que hoy); `ferias:notify` = acción `vender` (permiso `ventas`) **y** rol en
   `roles_notificar_asignacion`; `ferias:configurar` y `ferias:formularios` = acción `editar_feria` (permiso
   `gestion_ferias`, alias incluido) **y**, si existe, rol en `roles_configurar`. Los `FERIAS_ROLES_*` quedan como tope
   adicional, nunca como permiso suficiente. Cada petición relee el usuario (como hoy).
3. **`activo`**: el contrato lo da por activo si falta (como las reglas, `firestore.rules:53`). La API sigue **más
   estricta a propósito**: `UsuarioOperativo` y `AccesoAFeria` exigen `activo` booleano (falla cerrada ya probada en
   `AutorizacionDeFeriaTest.php:46-49`). El runbook verifica que los 5 usuarios lo tengan.
4. **Regla de compatibilidad de municipio**: (a) `municipioId` manda sobre `tenantId`; si un documento trae los dos y
   difieren, el perfil no vale. (b) Feria sin municipio = legado: la opera cualquier operador habilitado (igual que el
   front). (c) Usuario sin municipio: sirve mientras `FERIAS_TENANT_ID` esté vacío; con la variable definida se rechaza
   (falla cerrada, igual que hoy) ⇒ el backfill B4 del runbook sigue siendo prerrequisito y no se relaja en código.
   (d) devs opera cualquier municipio.
5. **Monto = venta guardada.** El worker reemplaza cada `puestosAsignados[].monto` por el `venta.montoVenta` del único
   puesto `vendido` con ese sector y número (en `puestos` o `puestos_extra`), sin `ventaRetirada`. Sin venta, ambigua o
   retirada ⇒ «No registrado». Nunca se recalcula con la matriz. Discrepancias se registran sin datos de la persona.
6. **Panel acepta Sanctum** con `ferias:read` además del ID token de Firebase (transición); la autorización por feria,
   municipio y permiso es la misma por los dos caminos.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, es una tabla de datos (el contrato JSON) leída por una clase de
  funciones puras y cuatro puntos de llamada; un Strategy o un Specification agregarían indirección sin un segundo
  algoritmo que intercambiar.

## Decisiones del arquitecto jefe (7-nov) — prevalecen sobre este plan

- **Tenant:** con `FERIAS_TENANT_ID` configurado, un usuario o feria SIN tenant se ACEPTA (proyecto de un solo municipio);
  solo se rechaza si declara un tenant DISTINTO. El backfill B4 NO es prerrequisito (va después con el filtro del listado).
  Ajusta cualquier tarea o test que exija lo contrario.
- **RUT completo:** se mantiene el comportamiento actual (solo rol admin, con motivo y traza); no crear permiso nuevo.
- Base de construcción: la rama `feature/claude-api-formulario-sin-feria-20261106` ya endurecida, con
  `feature/claude-api-textos-notificaciones-20261106` mergeada primero (Tarea 0: merge sin perder nada de ninguna).

## Tarea 1 — Contrato de permisos versionado, generado desde el front, con paridad

Archivos nuevos:
- `tools/contratos/generar-permisos.mjs`
- `resources/contratos/permisos-ferias.json` (generado; se commitea)
- `tests/js/contrato-permisos.test.mjs`
- `app/Ferias/Permisos/PermisosFerias.php`
- `tests/Unit/Ferias/PermisosFeriasContratoTest.php`

Generador (`tools/contratos/generar-permisos.mjs`, ESM, sin dependencias):

```js
// tools/contratos/generar-permisos.mjs — genera resources/contratos/permisos-ferias.json desde permisos.js del front.
// Uso: node tools/contratos/generar-permisos.mjs <ruta a venta-puestos/app/src/lib/permisos.js> > resources/contratos/permisos-ferias.json
import { createHash } from 'node:crypto';
import { mkdtempSync, readFileSync, rmSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join, resolve } from 'node:path';
import { pathToFileURL } from 'node:url';

export const PERFILES = Object.freeze({
  devs: { rol: 'devs', activo: true },
  admin_sin_permisos: { rol: 'admin', activo: true, municipioId: 'm1' },
  admin_gestion: { rol: 'admin', activo: true, permisos: ['gestion_ferias'], municipioId: 'm1' },
  admin_alias: { rol: 'admin', activo: true, permisos: ['configurar_ferias'], municipioId: 'm1' },
  admin_ventas: { rol: 'admin', activo: true, permisos: ['ventas', 'historial', 'desconocido'], tenantId: 'm1' },
  admin_permisos_texto: { rol: 'admin', activo: true, permisos: 'gestion_ferias', municipioId: 'm1' },
  admin_sin_tenant: { rol: 'admin', activo: true, permisos: ['gestion_ferias', 'gestion_puestos', 'ventas', 'historial', 'sobrescribir_ventas', 'eliminar_ventas', 'agregar_puestos', 'eliminar_puestos'] },
  admin_inactivo: { rol: 'admin', activo: false, permisos: ['gestion_ferias'], municipioId: 'm1' },
  admin_sin_activo: { rol: 'admin', permisos: ['gestion_ferias'], municipioId: 'm1' },
  vendedor_f1: { rol: 'vendedor', activo: true, feriasAsignadas: ['f1'], permisos: ['gestion_ferias'], municipioId: 'm1' },
  vendedor_sin_ferias: { rol: 'vendedor', activo: true, municipioId: 'm1' },
  alcalde: { rol: 'alcalde', activo: true, municipioId: 'm1' },
  desconocido: { rol: 'otro', activo: true, permisos: ['gestion_ferias'] },
});

export const CONTEXTOS = Object.freeze({
  ninguno: null,
  feria_legado: { feriaId: 'f1', feria: {} },
  feria_m1: { feriaId: 'f1', feria: { municipioId: 'm1' } },
  feria_m2: { feriaId: 'f1', feria: { tenantId: 'm2' } },
  otra_feria: { feriaId: 'f2', feria: {} },
});

/** Importa permisos.js desde una copia .mjs temporal: funciona aunque el package del front no sea "type": "module". */
async function importar(bytes) {
  const dir = mkdtempSync(join(tmpdir(), 'contrato-permisos-'));
  try {
    const archivo = join(dir, 'permisos.mjs');
    writeFileSync(archivo, bytes);
    return await import(pathToFileURL(archivo).href);
  } finally {
    rmSync(dir, { recursive: true, force: true });
  }
}

export async function generar(rutaPermisos) {
  const bytes = readFileSync(resolve(rutaPermisos));
  const m = await importar(bytes);
  const acciones = Object.fromEntries(
    Object.entries(m.ACCIONES).map(([id, a]) => [id, { roles: [...a.roles], permiso: a.permiso }]),
  );
  const casos = [];
  for (const [perfil, datos] of Object.entries(PERFILES)) {
    for (const accion of Object.keys(m.ACCIONES)) {
      for (const [contexto, ctx] of Object.entries(CONTEXTOS)) {
        const r = m.autorizar(datos, accion, ctx === null ? undefined : ctx);
        casos.push({ perfil, accion, contexto, permitido: r.permitido, motivo: r.permitido ? null : r.motivo });
      }
    }
  }
  return {
    version: 1,
    fuente: {
      archivo: 'venta-puestos:app/src/lib/permisos.js',
      sha256: createHash('sha256').update(bytes).digest('hex'),
    },
    permisos: [...m.PERMISOS],
    roles: [...m.ROLES],
    permisosFijos: Object.fromEntries(Object.entries(m.PERMISOS_FIJOS).map(([rol, lista]) => [rol, [...lista]])),
    alias: { configurar_ferias: m.validarPermisos(['configurar_ferias']).permisos[0] },
    acciones,
    perfiles: PERFILES,
    contextos: CONTEXTOS,
    permisosEfectivos: Object.fromEntries(Object.entries(PERFILES).map(([id, p]) => [id, m.permisosEfectivos(p)])),
    casos,
  };
}

export function serializar(contrato) {
  return `${JSON.stringify(contrato, null, 2)}\n`;
}

if (process.argv[1] && import.meta.url === pathToFileURL(resolve(process.argv[1])).href) {
  if (!process.argv[2]) {
    process.stderr.write('Uso: node tools/contratos/generar-permisos.mjs <ruta a permisos.js>\n');
    process.exit(2);
  }
  process.stdout.write(serializar(await generar(process.argv[2])));
}
```

Generar el JSON (una vez, y cada vez que cambie `permisos.js`):
`node tools/contratos/generar-permisos.mjs /home/cesar/Dev/muni/.worktrees/vp-permisos-20261106/app/src/lib/permisos.js > resources/contratos/permisos-ferias.json`
(13 perfiles × 15 acciones × 5 contextos = 975 casos; `fuente.sha256` debe ser `2c81ee98…286c`).

`App\Ferias\Permisos\PermisosFerias` (`final`, solo métodos estáticos, sin estado salvo la caché del JSON):

```php
private const RUTA = __DIR__.'/../../../resources/contratos/permisos-ferias.json';
/** @return array<string, mixed> */ public static function contrato(): array; // json_decode JSON_THROW_ON_ERROR, cacheado en static; si falta version/permisos/roles/permisosFijos/alias/acciones ⇒ RuntimeException('El contrato de permisos está incompleto.')
public static function version(): int;
public static function huellaFuente(): string;
/** @param array<array-key, mixed> $perfil */ public static function perfilActivo(array $perfil): bool;      // ! array_key_exists('activo') || activo === true
/** @param array<array-key, mixed> $perfil @return list<string> */ public static function permisosEfectivos(array $perfil): array;
/** @param array<array-key, mixed> $perfil */ public static function tienePermiso(array $perfil, string $permiso): bool;
/** @param array<array-key, mixed> $doc */ public static function municipioDe(array $doc): mixed;           // municipioId si la clave existe; si no tenantId si existe; si no ''
/** @param array<array-key, mixed> $perfil @param array<array-key, mixed> $feria */ public static function operaFeria(array $perfil, array $feria, string $feriaId): bool;
/** @param array<array-key, mixed> $perfil @param array<array-key, mixed>|null $contexto @return array{permitido: bool, motivo: 'inactivo'|'rol'|'permiso'|'feria'|null} */
public static function autorizar(array $perfil, string $accion, ?array $contexto = null): array;
```

Semántica exacta (calco de `permisos.js`): `permisosEfectivos` = `[]` si inactivo; rol `admin` ⇒ si `permisos` no es lista
(`array_is_list`) `[]`, si no normaliza con `alias` y devuelve los de `permisos` (orden del contrato) presentes, comparando
con `in_array(…, true)` (lo que no es texto no cuenta); rol con entrada en `permisosFijos` ⇒ esa lista; otro rol ⇒ `[]`.
`operaFeria`: vendedor sin `feriaId` en `feriasAsignadas` (lista, estricto) ⇒ false; luego `municipioDe($feria) === ''`
o rol `devs` o (`municipioId` existe en el perfil y `=== $mf`) o (`tenantId` existe y `=== $mf`). `autorizar`: acción
desconocida ⇒ `InvalidArgumentException('Acción desconocida: '.$accion)`; inactivo ⇒ `inactivo`; rol fuera de
`acciones[a].roles` ⇒ `rol`; permiso no nulo y no efectivo ⇒ `permiso`; si `$contexto` es arreglo con la clave `feriaId`
y `operaFeria($perfil, is_array($contexto['feria'] ?? null) ? $contexto['feria'] : null …)` falla ⇒ `feria` (feria que
no es arreglo ⇒ false, como `esObjeto`). Permitido ⇒ `['permitido' => true, 'motivo' => null]`.

Test node (`tests/js/contrato-permisos.test.mjs`):

```js
// tests/js/contrato-permisos.test.mjs — no modificar sin el arquitecto.
// Contrato de permisos: el JSON de la API es el que genera permisos.js del front.
// La paridad byte a byte se corre con PERMISOS_FRONT=<ruta a venta-puestos/app/src/lib/permisos.js>.
import test from 'node:test';
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { fileURLToPath } from 'node:url';
import { generar, serializar } from '../../tools/contratos/generar-permisos.mjs';

const RUTA = fileURLToPath(new URL('../../resources/contratos/permisos-ferias.json', import.meta.url));
const texto = readFileSync(RUTA, 'utf8');
const contrato = JSON.parse(texto);
const caso = (p, a, c) => contrato.casos.find((x) => x.perfil === p && x.accion === a && x.contexto === c);

test('declara versión, fuente con sha256, los ocho permisos, los cuatro roles y el alias heredado', () => {
  assert.equal(contrato.version, 1);
  assert.match(contrato.fuente.sha256, /^[0-9a-f]{64}$/);
  assert.deepEqual(contrato.permisos, [
    'gestion_ferias', 'gestion_puestos', 'ventas', 'historial',
    'sobrescribir_ventas', 'eliminar_ventas', 'agregar_puestos', 'eliminar_puestos',
  ]);
  assert.deepEqual(contrato.roles, ['devs', 'admin', 'vendedor', 'alcalde']);
  assert.deepEqual(contrato.alias, { configurar_ferias: 'gestion_ferias' });
  assert.deepEqual(contrato.acciones.vender, { roles: ['devs', 'admin', 'vendedor'], permiso: 'ventas' });
  assert.deepEqual(contrato.acciones.editar_feria, { roles: ['devs', 'admin'], permiso: 'gestion_ferias' });
});

test('cubre cada perfil × acción × contexto exactamente una vez', () => {
  const total = Object.keys(contrato.perfiles).length * Object.keys(contrato.acciones).length
    * Object.keys(contrato.contextos).length;
  assert.equal(contrato.casos.length, total);
  assert.equal(new Set(contrato.casos.map((c) => `${c.perfil}|${c.accion}|${c.contexto}`)).size, total);
});

test('casos ancla: alias, denegar por defecto, vendedor ajeno, municipio y legado', () => {
  assert.deepEqual(caso('admin_alias', 'editar_feria', 'ninguno'),
    { perfil: 'admin_alias', accion: 'editar_feria', contexto: 'ninguno', permitido: true, motivo: null });
  assert.equal(caso('admin_sin_permisos', 'vender', 'ninguno').motivo, 'permiso');
  assert.equal(caso('admin_permisos_texto', 'editar_feria', 'ninguno').motivo, 'permiso');
  assert.equal(caso('vendedor_f1', 'vender', 'otra_feria').motivo, 'feria');
  assert.equal(caso('vendedor_f1', 'editar_feria', 'ninguno').motivo, 'rol');
  assert.equal(caso('admin_ventas', 'vender', 'feria_m2').motivo, 'feria');
  assert.equal(caso('admin_ventas', 'vender', 'feria_legado').permitido, true);
  assert.equal(caso('admin_sin_tenant', 'vender', 'feria_m1').motivo, 'feria');
  assert.equal(caso('devs', 'vender', 'feria_m2').permitido, true);
  assert.equal(caso('admin_inactivo', 'vender', 'ninguno').motivo, 'inactivo');
  assert.equal(caso('admin_sin_activo', 'editar_feria', 'ninguno').permitido, true);
  assert.equal(caso('desconocido', 'editar_feria', 'ninguno').motivo, 'rol');
  assert.equal(caso('alcalde', 'ver_historial', 'feria_legado').permitido, true);
  assert.deepEqual(contrato.permisosEfectivos.admin_ventas, ['ventas', 'historial']);
});

const front = process.env.PERMISOS_FRONT ?? '';
test('paridad: regenerar desde permisos.js del front da el mismo archivo byte a byte',
  { skip: front === '' ? 'sin PERMISOS_FRONT' : false },
  async () => {
    assert.equal(serializar(await generar(front)), texto);
  });
```

Test PHP (`tests/Unit/Ferias/PermisosFeriasContratoTest.php`):

```php
<?php

declare(strict_types=1);

// tests/Unit/Ferias/PermisosFeriasContratoTest.php — no modificar sin el arquitecto.
// La lógica PHP reproduce permisos.js del front en TODOS los casos del contrato generado.
use App\Ferias\Permisos\PermisosFerias;

$contrato = json_decode(
    (string) file_get_contents(__DIR__.'/../../../resources/contratos/permisos-ferias.json'),
    true,
    flags: JSON_THROW_ON_ERROR,
);

it('lee el contrato versionado del disco', function () use ($contrato) {
    expect(PermisosFerias::version())->toBe($contrato['version'])
        ->and(PermisosFerias::huellaFuente())->toBe($contrato['fuente']['sha256'])
        ->and(PermisosFerias::contrato()['acciones'])->toBe($contrato['acciones']);
});

it('los permisos efectivos de cada perfil son los del front', function (string $perfil) use ($contrato) {
    expect(PermisosFerias::permisosEfectivos($contrato['perfiles'][$perfil]))
        ->toBe($contrato['permisosEfectivos'][$perfil]);
})->with(array_keys($contrato['perfiles']));

it('autorizar da el mismo resultado y el mismo motivo que el front en los 975 casos', function () use ($contrato) {
    $distintos = [];

    foreach ($contrato['casos'] as $caso) {
        $r = PermisosFerias::autorizar(
            $contrato['perfiles'][$caso['perfil']],
            $caso['accion'],
            $contrato['contextos'][$caso['contexto']],
        );

        if ($r !== ['permitido' => $caso['permitido'], 'motivo' => $caso['motivo']]) {
            $distintos[] = $caso['perfil'].'|'.$caso['accion'].'|'.$caso['contexto'];
        }
    }

    expect(count($contrato['casos']))->toBe(975)
        ->and($distintos)->toBe([]);
});

it('municipioDe prefiere municipioId, luego tenantId, y vacío si no hay', function () {
    expect(PermisosFerias::municipioDe(['municipioId' => 'm1', 'tenantId' => 'm2']))->toBe('m1')
        ->and(PermisosFerias::municipioDe(['tenantId' => 'm2']))->toBe('m2')
        ->and(PermisosFerias::municipioDe([]))->toBe('');
});

it('una acción desconocida lanza, igual que el front', function () {
    PermisosFerias::autorizar(['rol' => 'devs', 'activo' => true], 'volar');
})->throws(InvalidArgumentException::class, 'Acción desconocida: volar');
```

Verificación (rojo antes: los archivos no existen; verde después):
- `verificar.sh api-sincronizacion 1 --rojo 'node --test tests/js/contrato-permisos.test.mjs'` (falla: no existe el generador/JSON).
- `verificar.sh api-sincronizacion 1 'node --test tests/js/contrato-permisos.test.mjs'` → 3 pass, 1 skipped.
- `verificar.sh api-sincronizacion 1 'PERMISOS_FRONT=/home/cesar/Dev/muni/.worktrees/vp-permisos-20261106/app/src/lib/permisos.js node --test tests/js/contrato-permisos.test.mjs'` → 4 pass, 0 skipped.
- `verificar.sh api-sincronizacion 1 'TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sincro tests/Unit/Ferias/PermisosFeriasContratoTest.php'` → 0 fallos.

Criterios: JSON generado (no escrito a mano) con sha `2c81ee98…286c`; 975 casos idénticos en PHP; commit
`feat(ferias): contrato de permisos generado desde el front con prueba de paridad`.

## Tarea 2 — El perfil operativo lleva permisos y municipio; el panel respeta el municipio de la feria

Archivos: `app/Ferias/UsuarioOperativo.php`, `app/Ferias/AccesoAFeria.php`, `app/Ferias/Panel/AutorizacionDeFeria.php`,
nuevos `tests/Unit/Ferias/UsuarioOperativoPermisosTest.php` y `tests/Feature/Ferias/Panel/TenantDelPanelTest.php`.

Contratos:
- `UsuarioOperativo`: nuevo parámetro final del constructor `public array $permisos = []` (`list<string>`).
  `desdeFirebase`: `permisos` = si `array_is_list`, sus elementos que son texto, sin repetir, en orden; si no (o falta) `[]`
  (el perfil sigue siendo válido). Municipio: `array_key_exists('municipioId')` ⇒ ese valor; si no `tenantId`; si el
  documento trae **los dos** y difieren ⇒ `null`. El filtro contra `FERIAS_TENANT_ID` (`:81`) y la exigencia de `activo`
  booleano (`:51-55`) no cambian.
  Nuevos: `/** @return array<string, mixed> */ public function perfil(): array` = `['rol','activo','permisos','feriasAsignadas']`
  más `'municipioId' => $this->tenantId` si no es null; `public function puedeAccion(string $accion, ?array $feria = null, ?string $feriaId = null): bool`
  = `PermisosFerias::autorizar($this->perfil(), $accion, $feria === null ? null : ['feriaId' => (string) $feriaId, 'feria' => $feria])['permitido']`.
- `AccesoAFeria::opera(?array $usuario, string $feriaId, ?array $feria = null): bool`: lo de hoy (`:35-55`) y, si
  `$feria !== null`, además `PermisosFerias::operaFeria($usuario, $feria, $feriaId)`. Las llamadas de
  `FirestoreRest.php:1006` y del doble (`RepositorioFeriasEnMemoria.php:1191`) no cambian (guarda secundaria).
- `AutorizacionDeFeria::autorizar` (`:61-72`): tras `AccesoAFeria::opera($usuario, $feriaId)` (sin feria) lee
  `$this->repo->feria($feriaId)` (`IdentificadorInvalido` ⇒ `[]`, `null` ⇒ `[]`, otra excepción ⇒ 503 `servicio`
  «El servicio no está disponible. Intenta en unos minutos.») y vuelve a llamar `opera($usuario, $feriaId, $feria)`;
  false ⇒ el mismo 403 `sin_permiso` «No tienes permiso para operar esta feria.». La feria se lee **después** del 422 y
  del 403 por usuario (no cambia el orden que fija `AutorizacionDeFeriaTest.php:56-59`).

```php
<?php

declare(strict_types=1);

// tests/Unit/Ferias/UsuarioOperativoPermisosTest.php — no modificar sin el arquitecto.
use App\Ferias\UsuarioOperativo;

/** @param array<string, mixed> $extra */
function perfilOperativo(array $extra): ?UsuarioOperativo
{
    return UsuarioOperativo::desdeFirebase('uid-a', array_merge(['uid' => 'uid-a', 'rol' => 'admin', 'activo' => true], $extra));
}

it('lee permisos como lista de textos, sin repetir y en su orden', function () {
    expect(perfilOperativo(['permisos' => ['ventas', 7, 'ventas', 'gestion_ferias']])?->permisos)
        ->toBe(['ventas', 'gestion_ferias']);
});

it('sin la clave o con algo que no es lista no hay permisos, y el perfil sigue valiendo', function (mixed $permisos) {
    $u = perfilOperativo($permisos === 'AUSENTE' ? [] : ['permisos' => $permisos]);

    expect($u)->not->toBeNull()->and($u?->permisos)->toBe([]);
})->with(['AUSENTE', 'gestion_ferias', [['a' => 'ventas']], null]);

it('municipioId manda sobre tenantId; si los dos existen y difieren el perfil no vale', function () {
    expect(perfilOperativo(['municipioId' => 'm1'])?->tenantId)->toBe('m1')
        ->and(perfilOperativo(['tenantId' => 'm1'])?->tenantId)->toBe('m1')
        ->and(perfilOperativo(['municipioId' => 'm1', 'tenantId' => 'm1'])?->tenantId)->toBe('m1')
        ->and(perfilOperativo(['municipioId' => 'm1', 'tenantId' => 'm2']))->toBeNull();
});

it('con FERIAS_TENANT_ID definido un perfil sin municipio no entra (backfill B4 obligatorio)', function () {
    $doc = ['uid' => 'uid-a', 'rol' => 'admin', 'activo' => true];

    expect(UsuarioOperativo::desdeFirebase('uid-a', $doc, 'municipio-graneros'))->toBeNull()
        ->and(UsuarioOperativo::desdeFirebase('uid-a', $doc + ['municipioId' => 'municipio-graneros'], 'municipio-graneros'))->not->toBeNull()
        ->and(UsuarioOperativo::desdeFirebase('uid-a', $doc, null))->not->toBeNull();
});

it('puedeAccion aplica el contrato del front: alias, denegar por defecto, municipio y ferias asignadas', function () {
    $alias = perfilOperativo(['permisos' => ['configurar_ferias'], 'municipioId' => 'm1']);
    $sinPermisos = perfilOperativo(['municipioId' => 'm1']);
    $ventas = perfilOperativo(['permisos' => ['ventas'], 'municipioId' => 'm1']);
    $vendedor = UsuarioOperativo::desdeFirebase('uid-v', [
        'uid' => 'uid-v', 'rol' => 'vendedor', 'activo' => true, 'feriasAsignadas' => ['f1'],
    ]);

    expect($alias?->puedeAccion('editar_feria'))->toBeTrue()
        ->and($sinPermisos?->puedeAccion('vender'))->toBeFalse()
        ->and($ventas?->puedeAccion('vender', ['municipioId' => 'm1'], 'f1'))->toBeTrue()
        ->and($ventas?->puedeAccion('vender', ['tenantId' => 'm2'], 'f1'))->toBeFalse()
        ->and($ventas?->puedeAccion('vender', [], 'f1'))->toBeTrue()
        ->and($vendedor?->puedeAccion('vender', [], 'f1'))->toBeTrue()
        ->and($vendedor?->puedeAccion('vender', [], 'f2'))->toBeFalse()
        ->and($vendedor?->puedeAccion('editar_feria'))->toBeFalse();
});

it('la API sigue exigiendo activo booleano (más estricta que las reglas, a propósito)', function () {
    expect(UsuarioOperativo::desdeFirebase('uid-a', ['uid' => 'uid-a', 'rol' => 'admin']))->toBeNull()
        ->and(perfilOperativo(['activo' => 'true']))->toBeNull();
});
```

```php
<?php

declare(strict_types=1);

// tests/Feature/Ferias/Panel/TenantDelPanelTest.php — no modificar sin el arquitecto.
use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Contratos\VerificadorIdToken;
use App\Ferias\Panel\AutorizacionDeFeria;
use App\Ferias\Panel\FuncionarioDeFeria;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;
use Tests\Fakes\IdTokenFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;

beforeEach(function () {
    $this->repo = new RepositorioFeriasEnMemoria;
    $this->repo->usuarios = [
        'uAdminM1' => ['rol' => 'admin', 'activo' => true, 'municipioId' => 'm1'],
        'uAdminSinMunicipio' => ['rol' => 'admin', 'activo' => true],
        'uDevs' => ['rol' => 'devs', 'activo' => true],
        'uVendM1' => ['rol' => 'vendedor', 'activo' => true, 'feriasAsignadas' => ['fM2', 'fLegado'], 'tenantId' => 'm1'],
    ];
    $this->repo->definirFeria('fLegado', ['nombre' => 'Feria antigua']);
    $this->repo->definirFeria('fM1', ['nombre' => 'Feria M1', 'municipioId' => 'm1']);
    $this->repo->definirFeria('fM2', ['nombre' => 'Feria M2', 'tenantId' => 'm2']);
    app()->instance(RepositorioFerias::class, $this->repo);
    app()->instance(VerificadorIdToken::class, new IdTokenFalso([
        'tok-admin-m1' => 'uAdminM1', 'tok-admin-sin' => 'uAdminSinMunicipio',
        'tok-devs' => 'uDevs', 'tok-vend-m1' => 'uVendM1',
    ]));
    Route::get('/_prueba/tenant/{feriaId}', function (Request $r, string $feriaId) {
        $f = app(AutorizacionDeFeria::class)->autorizar($r, $feriaId);

        return $f instanceof FuncionarioDeFeria ? response()->json(['rol' => $f->rol]) : $f;
    });
});

it('el admin opera las ferias de su municipio, las antiguas sin municipio y las que no existen (como hoy)', function () {
    test()->withToken('tok-admin-m1')->getJson('/_prueba/tenant/fM1')->assertOk();
    test()->withToken('tok-admin-m1')->getJson('/_prueba/tenant/fLegado')->assertOk();
    test()->withToken('tok-vend-m1')->getJson('/_prueba/tenant/fLegado')->assertOk();
    test()->withToken('tok-admin-m1')->getJson('/_prueba/tenant/fNoExiste')->assertOk();
});

it('nadie opera la feria de otro municipio, ni el admin sin municipio la de uno; mismo 403 de siempre', function (string $tok, string $feria) {
    $r = test()->withToken($tok)->getJson('/_prueba/tenant/'.$feria)->assertForbidden();

    expect($r->json())->toBe(['ok' => false, 'codigo' => 'sin_permiso', 'mensaje' => 'No tienes permiso para operar esta feria.']);
})->with([
    ['tok-admin-m1', 'fM2'],
    ['tok-vend-m1', 'fM2'],
    ['tok-admin-sin', 'fM1'],
]);

it('devs opera cualquier municipio', function () {
    test()->withToken('tok-devs')->getJson('/_prueba/tenant/fM2')->assertOk();
});

it('si la feria no se puede leer responde 503 y no autoriza', function () {
    $this->repo->fallosDeFeria = ['fM1'];

    test()->withToken('tok-admin-m1')->getJson('/_prueba/tenant/fM1')
        ->assertStatus(503)->assertJsonPath('codigo', 'servicio');
});
```

Ajustes autorizados: ninguno (los tests de `UsuarioOperativoTest.php` y `AutorizacionDeFeriaTest.php` deben seguir verdes sin tocarlos).

Verificación: `--rojo` con las dos rutas nuevas (fallan: no existe `permisos`/`puedeAccion`; `fM2` responde 200); verde:
`verificar.sh api-sincronizacion 2 'TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sincro tests/Unit/Ferias/UsuarioOperativoPermisosTest.php tests/Unit/Ferias/UsuarioOperativoTest.php tests/Feature/Ferias/Panel'` → 0 fallos.
Commit `feat(ferias): el perfil operativo lee permisos y el panel respeta el municipio de la feria`.

## Tarea 3 — Abilities y autorización por permiso: intercambio, aviso de asignación y contacto

Archivos: nuevo `app/Ferias/Permisos/AbilitiesFerias.php`; `app/Http/Controllers/Auth/ApiAuthenticationController.php`
(`:92-98`); `app/Http/Controllers/Ferias/InscripcionController.php` (`:482-492` y la lectura de feria `:546-552`);
`app/Ferias/Panel/FuncionarioDeFeria.php`; `app/Ferias/Panel/AutorizacionDeFeria.php` (`:79`); nuevo
`tests/Feature/Ferias/PermisosGranularesApiTest.php`.

```php
final class AbilitiesFerias
{
    public const LEER = 'ferias:read';
    public const NOTIFICAR = 'ferias:notify';
    public const CONFIGURAR = 'ferias:configurar';
    public const FORMULARIOS = 'ferias:formularios';
    /** Acción del contrato que exige cada ability (LEER no tiene: es el rol de roles_api). */
    private const ACCION = [self::NOTIFICAR => 'vender', self::CONFIGURAR => 'editar_feria', self::FORMULARIOS => 'editar_feria'];
    /** Tope de roles por entorno; si la clave no existe o no es lista, no hay tope (el permiso decide). */
    private const TOPE = [self::NOTIFICAR => 'ferias.roles_notificar_asignacion', self::CONFIGURAR => 'ferias.roles_configurar', self::FORMULARIOS => 'ferias.roles_configurar'];
    public static function permite(UsuarioOperativo $operador, string $ability): bool;
    /** @return list<string> en el orden LEER, NOTIFICAR, CONFIGURAR, FORMULARIOS */
    public static function para(UsuarioOperativo $operador): array;
}
```
`permite`: LEER ⇒ `roles_api` es lista y `$operador->puede(...)`; ability desconocida ⇒ false; con tope lista ⇒ exige
`puede(...tope)`; y siempre `$operador->puedeAccion(ACCION[$ability])`.

Cambios:
- Intercambio `:92-98` ⇒ `$abilities = AbilitiesFerias::para($operador);` (el 403 por `roles_api` de `:63-70` queda).
- `notificarAsignacion` `:482` ⇒ `if ($usuario === null || ! AbilitiesFerias::permite($usuario, AbilitiesFerias::NOTIFICAR))`
  (mismo registro y mismo 403 «No tienes permiso para avisar asignaciones.»).
  Justo antes de `$forzado` (`:535`): leer la feria una vez (`IdentificadorInvalido` o `null` ⇒ `[]`; otra excepción ⇒
  `registrarAviso(…, 'sin_correo')` + `servicioNoDisponible()`, como hoy en `:546-552`) y exigir
  `$usuario->puedeAccion('vender', $feria, $feriaId)`; si no ⇒ `registrarAviso(…, 'sin_permiso')` y 403 `sin_permiso`
  «No tienes permiso para operar esta feria.». La lectura de `:546-552` se elimina y se reutiliza `$feria`.
- `FuncionarioDeFeria`: nuevo parámetro final `public array $perfil = []`; `puedeAsignar()` =
  rol en `ROLES_ASIGNAN` **y** `PermisosFerias::tienePermiso($this->perfil, 'ventas')`. `AutorizacionDeFeria:79` pasa
  `perfil: $datos`. `esAdministrador()` (RUT completo) no cambia (no hay permiso granular equivalente; ver matriz).

```php
<?php

declare(strict_types=1);

// tests/Feature/Ferias/PermisosGranularesApiTest.php — no modificar sin el arquitecto.
use App\Ferias\Contratos\DirectorioUsuarios;
use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Contratos\VerificadorIdToken;
use App\Ferias\Contratos\VerificadorIdTokenConClaims;
use App\Ferias\UsuarioOperativo;
use App\Models\FirebaseIdentity;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Tests\Fakes\DirectorioUsuariosFalso;
use Tests\Fakes\IdTokenConClaimsFalso;
use Tests\Fakes\IdTokenFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;

uses(RefreshDatabase::class);

const PG_INSCRIPCION = 'pgpgpgpgpgpgpgpgpgp1';

/** @param list<string> $permisos @param list<string> $ferias */
function operadorPg(string $uid, string $rol, array $permisos = [], array $ferias = []): UsuarioOperativo
{
    return new UsuarioOperativo(uid: $uid, rol: $rol, activo: true, feriasAsignadas: $ferias,
        puedeAutorizar: false, tenantId: null, nombre: null, permisos: $permisos);
}

/** @return array<string, mixed> */
function claimsPg(string $uid): array
{
    return ['sub' => $uid, 'iss' => 'https://securetoken.google.com/ferias-graneros', 'aud' => 'ferias-graneros',
        'iat' => now()->timestamp, 'exp' => now()->addHour()->timestamp, 'auth_time' => now()->timestamp,
        'firebase' => ['sign_in_second_factor' => 'phone']];
}

/** @return list<string> */
function intercambiarPg(string $uid): array
{
    FirebaseIdentity::create(['firebase_project_id' => 'ferias-graneros', 'firebase_uid' => $uid, 'active' => true]);

    return test()->postJson('/api/v1/auth/exchange', ['firebaseIdToken' => 'tok-'.$uid])->assertOk()->json('abilities');
}

describe('abilities del intercambio', function () {
    beforeEach(function () {
        config()->set('ferias.project_id', 'ferias-graneros');
        config()->set('ferias.exigir_mfa_api', true);
        config()->set('ferias.roles_api', ['devs', 'admin', 'vendedor']);
        config()->set('ferias.roles_notificar_asignacion', ['devs', 'admin']);
        $ops = [
            operadorPg('u-devs', 'devs'),
            operadorPg('u-admin-ventas', 'admin', ['ventas']),
            operadorPg('u-admin-nada', 'admin'),
            operadorPg('u-admin-alias', 'admin', ['configurar_ferias']),
            operadorPg('u-vend', 'vendedor', ['gestion_ferias'], ['f1']),
        ];
        app()->instance(DirectorioUsuarios::class, new DirectorioUsuariosFalso(collect($ops)->keyBy('uid')->all()));
        app()->instance(VerificadorIdTokenConClaims::class, new IdTokenConClaimsFalso(
            collect($ops)->mapWithKeys(fn (UsuarioOperativo $o) => ['tok-'.$o->uid => claimsPg($o->uid)])->all(),
        ));
    });

    it('cada ability sale del permiso explícito del contrato, no solo del rol', function (string $uid, array $esperadas) {
        expect(intercambiarPg($uid))->toBe($esperadas);
    })->with([
        'devs: todas' => ['u-devs', ['ferias:read', 'ferias:notify', 'ferias:configurar', 'ferias:formularios']],
        'admin con Registrar Ventas: avisa' => ['u-admin-ventas', ['ferias:read', 'ferias:notify']],
        'admin sin permisos: solo lee' => ['u-admin-nada', ['ferias:read']],
        'admin con el alias heredado: configura' => ['u-admin-alias', ['ferias:read', 'ferias:configurar', 'ferias:formularios']],
        'vendedor: su lista se ignora y su rol no avisa' => ['u-vend', ['ferias:read']],
    ]);

    it('FERIAS_ROLES_NOTIFICAR_ASIGNACION sigue siendo un tope', function () {
        config()->set('ferias.roles_notificar_asignacion', ['devs']);

        expect(intercambiarPg('u-admin-ventas'))->toBe(['ferias:read']);
    });
});

describe('aviso de asignación y contacto', function () {
    beforeEach(function () {
        Cache::flush();
        $repo = new RepositorioFeriasEnMemoria;
        $base = ['fechaInicio' => '2026-12-07T03:00:00.000Z', 'fechaFin' => '2026-12-09T03:00:00.000Z', 'lugarEvento' => 'Plaza de Armas'];
        $repo->espejos = [
            'fM1' => ['nombre' => 'Feria M1', 'abierta' => true, 'rubros' => []],
            'fM2' => ['nombre' => 'Feria M2', 'abierta' => true, 'rubros' => []],
        ];
        $repo->definirFeria('fM1', ['nombre' => 'Feria M1', 'municipioId' => 'm1'] + $base);
        $repo->definirFeria('fM2', ['nombre' => 'Feria M2', 'tenantId' => 'm2'] + $base);
        $repo->usuarios = [
            'uVentas' => ['rol' => 'admin', 'activo' => true, 'permisos' => ['ventas'], 'municipioId' => 'm1'],
            'uNada' => ['rol' => 'admin', 'activo' => true, 'municipioId' => 'm1'],
        ];
        foreach (['fM1', 'fM2'] as $f) {
            $repo->inscripciones[$f][PG_INSCRIPCION] = [
                'nombrePersona' => 'Ana Prueba Soto', 'rutId' => '123456785', 'email' => 'ana@correo.cl',
                'estado' => 'asignado', 'numero' => 'INS-PGA234',
                'puestosAsignados' => [['sector' => 'Sector Molino', 'numero' => 5, 'monto' => 20000]],
            ];
        }
        app()->instance(RepositorioFerias::class, $repo);
        app()->instance(VerificadorIdToken::class, new IdTokenFalso(['tok-ventas' => 'uVentas', 'tok-nada' => 'uNada']));
        Notification::fake();
    });

    it('un admin sin «Registrar Ventas» no avisa', function () {
        test()->withToken('tok-nada')
            ->postJson('/api/v1/inscripciones/fM1/notificar-asignacion', ['inscripcionId' => PG_INSCRIPCION])
            ->assertForbidden()
            ->assertJsonPath('codigo', 'sin_permiso')
            ->assertJsonPath('mensaje', 'No tienes permiso para avisar asignaciones.');
        Notification::assertNothingSent();
    });

    it('con el permiso no avisa en la feria de otro municipio', function () {
        test()->withToken('tok-ventas')
            ->postJson('/api/v1/inscripciones/fM2/notificar-asignacion', ['inscripcionId' => PG_INSCRIPCION])
            ->assertForbidden()
            ->assertJsonPath('codigo', 'sin_permiso')
            ->assertJsonPath('mensaje', 'No tienes permiso para operar esta feria.');
        Notification::assertNothingSent();
    });

    it('con el permiso avisa en la feria de su municipio', function () {
        test()->withToken('tok-ventas')
            ->postJson('/api/v1/inscripciones/fM1/notificar-asignacion', ['inscripcionId' => PG_INSCRIPCION])
            ->assertOk();
    });

    it('un admin sin «Registrar Ventas» no recibe el contacto para asignar', function () {
        test()->withToken('tok-nada')
            ->postJson('/api/v1/ferias/fM1/inscripciones/'.PG_INSCRIPCION.'/contacto')
            ->assertForbidden()
            ->assertJsonPath('codigo', 'sin_permiso')
            ->assertJsonPath('mensaje', 'No tienes permiso para asignar puestos.');
    });
});
```

Ajustes autorizados: en los tests existentes que hoy usan un **admin** para `notificar-asignacion`, `/contacto` o el
intercambio con aviso, agregar `'permisos' => ['ventas']` al documento del admin (o `permisos: ['ventas']` al
`UsuarioOperativo`). Nada más en esas líneas. Lista esperada (confírmala con la suite): `AvisoAsignacionAtomicoTest`,
`AvisoPorPuestoTest`, `ColaCifradaTest`, `DobleOptInTest`, `ForzarEndurecidoTest`, `InscripcionesApiTest`,
`LimitePrevioPorIpTest`, `MontoNoNegativoTest`, `NotificacionSinDatosPersonalesTest`, `NotificarSinRutEnUrlTest`,
`RegistroDeEnviosApiTest`, `RegistroDelAvisoTest`, `SoloCuerpoJsonTest`, `VoucherCorreoTest`,
`VoucherNormasIncompletasTest`, `Panel/ContactoAsignacionApiTest`, `Panel/TopeAtomicoDelPanelTest`,
`tests/Feature/ApiExigeSegundoFactorTest.php`. El commit los enumera.

Verificación: `--rojo` del archivo nuevo (falla: admin sin permisos recibe `ferias:notify` y avisa); verde del archivo
nuevo y luego `verificar.sh api-sincronizacion 3 'TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sincro tests/Feature'` → 0 fallos.
Commit `feat(ferias): abilities y aviso de asignación por permiso granular y municipio de la feria`.

## Tarea 4 — El voucher y el correo de asignación usan el monto de la venta guardada

Archivos: `app/Ferias/Contratos/RepositorioFerias.php` (nuevo método), `app/Ferias/Firebase/FirestoreRest.php`,
`tests/Fakes/RepositorioFeriasEnMemoria.php`, nuevos `app/Ferias/Voucher/MontoDeVenta.php` y
`app/Ferias/Voucher/MontosDesdeVentas.php`, `app/Notifications/NotificacionConVoucher.php` (`datos()`, `:309-323`),
`tests/Support/PruebaDeFerias.php` (helper), nuevo `tests/Feature/Ferias/VoucherMontoDeLaVentaTest.php`.

Contratos:
- `MontoDeVenta::desde(mixed $venta): ?int` (puro): `$venta` arreglo; `ventaRetirada === true` ⇒ null; `montoVenta` int > 0
  o float entero > 0 ⇒ int; otro ⇒ null.
- `RepositorioFerias::montoVendido(string $feriaId, string $sector, string $numero): ?int` — el monto del ÚNICO puesto con
  `estado == 'vendido'`, ese `sector` y ese `numero`, entre `puestos` y `puestos_extra`; 0 o más de uno ⇒ null.
  `FirestoreRest`: por cada colección de `COLECCIONES_DE_PUESTOS` un `runQuery` con tres filtros `EQUAL` (`estado`,
  `sector`, `numero` — entero si `ctype_digit`, si no texto; si el entero no encuentra nada, se repite con el texto),
  límite 2 y `select` = `['estado', 'sector', 'numero', 'venta.montoVenta', 'venta.ventaRetirada']` (nunca datos del
  comprador). Sin `FuncionarioDeFeria`: lo llama el worker, no un usuario. Doble: recorre `$this->ventas[$feriaId]`,
  compara `estado`, `sector` (===) y `(string) numero`, y usa `MontoDeVenta::desde`.
- `MontosDesdeVentas::aplicar(array $inscripcion, string $feriaId, RepositorioFerias $repo): array` — si
  `puestosAsignados` es arreglo, para cada puesto arreglo: sector texto no vacío y número (int o texto) no vacío ⇒
  `montoVendido`; null ⇒ quita `monto` y `Log::warning('ferias.voucher.sin_venta', ['feriaId' => …, 'clave' => ClaveDeAsignacion::de(…)])`;
  int ⇒ si la inscripción traía un monto numérico distinto, `Log::warning('ferias.voucher.monto_distinto', mismo contexto)`;
  luego `monto = int`. Las excepciones del repositorio se propagan (la cola reintenta; nunca se imprime el monto del cliente).
- `NotificacionConVoucher::datos()`: `$inscripcion = MontosDesdeVentas::aplicar($inscripcion, $this->feriaId, app(RepositorioFerias::class));`
  antes de `DatosVoucher::desde`. `DatosVoucher` no cambia.
- `PruebaDeFerias::venderLosPuestos(string $feriaId, array $puestosAsignados): void` — por cada puesto define una venta
  `['estado' => 'vendido', 'sector' => …, 'numero' => …, 'venta' => ['montoVenta' => $p['monto']]]` (sin `montoVenta`
  si el puesto no trae `monto`), id `'venta-'.$i`.

```php
<?php

declare(strict_types=1);

// tests/Feature/Ferias/VoucherMontoDeLaVentaTest.php — no modificar sin el arquitecto.
use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Contratos\VerificadorIdToken;
use App\Notifications\PuestoAsignado;
use Illuminate\Notifications\AnonymousNotifiable;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Notification;
use Tests\Fakes\IdTokenFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;
use Tests\Support\PruebaDeFerias;
use Tests\Support\TextoDelPdf;

/*
| El monto del voucher y del correo es el de la VENTA guardada
| (ferias/{f}/puestos|puestos_extra/{id}.venta.montoVenta), nunca el que el
| navegador copió en la inscripción ni uno recalculado con la matriz.
*/

const VM_ID = 'vmvmvmvmvmvmvmvmvmv1';

beforeEach(function () {
    Cache::flush();
    $repo = new RepositorioFeriasEnMemoria;
    $repo->espejos = ['f1' => ['nombre' => 'Feria 1', 'abierta' => true, 'rubros' => []]];
    $repo->definirFeria('f1', [
        'nombre' => 'Feria de Navidad',
        'fechaInicio' => '2026-12-07T03:00:00.000Z',
        'fechaFin' => '2026-12-09T03:00:00.000Z',
        'lugarEvento' => 'Plaza de Armas',
    ]);
    $repo->usuarios = ['uA' => ['rol' => 'admin', 'activo' => true, 'permisos' => ['ventas']]];
    app()->instance(RepositorioFerias::class, $repo);
    app()->instance(VerificadorIdToken::class, new IdTokenFalso(['tok-a' => 'uA']));
    Notification::fake();
});

/**
 * @param  list<array<string, mixed>>  $puestos
 * @return list<string> el texto del PDF y del correo de cada aviso
 */
function avisarYLeer(array $puestos): array
{
    PruebaDeFerias::repo()->inscripciones['f1'][VM_ID] = [
        'nombrePersona' => 'Ana Prueba Soto', 'rutId' => '123456785', 'email' => 'ana@correo.cl',
        'estado' => 'asignado', 'numero' => 'INS-VMA234', 'puestosAsignados' => $puestos,
    ];
    PruebaDeFerias::caso()->withToken('tok-a')
        ->postJson('/api/v1/inscripciones/f1/notificar-asignacion', ['inscripcionId' => VM_ID])
        ->assertOk();

    $textos = [];
    Notification::assertSentOnDemand(PuestoAsignado::class, function ($n) use (&$textos): bool {
        $correo = $n->toMail(new AnonymousNotifiable);
        $lineas = array_map('strval', array_merge($correo->introLines, $correo->outroLines));
        $textos[] = TextoDelPdf::de((string) $correo->rawAttachments[0]['data'])."\n".implode("\n", $lineas);

        return true;
    });

    return $textos;
}

it('el monto sale de la venta guardada aunque la inscripción diga otro, y la diferencia queda registrada sin datos de la persona', function () {
    Log::spy();
    PruebaDeFerias::repo()->definirVenta('f1', 'p5', ['estado' => 'vendido', 'sector' => 'Sector Molino', 'numero' => 5, 'venta' => ['montoVenta' => 20000]]);

    $textos = avisarYLeer([['sector' => 'Sector Molino', 'numero' => 5, 'monto' => 99000]]);

    expect($textos[0])->toContain('$ 20.000')->not->toContain('99.000');
    Log::shouldHaveReceived('warning')->withArgs(fn (string $m, array $c = []): bool => $m === 'ferias.voucher.monto_distinto'
        && ($c['feriaId'] ?? null) === 'f1'
        && ! str_contains((string) json_encode($c), 'Ana')
        && ! str_contains((string) json_encode($c), 'ana@correo.cl'));
});

it('sin venta guardada el puesto dice «No registrado» aunque la inscripción traiga monto', function () {
    $textos = avisarYLeer([['sector' => 'Sector Molino', 'numero' => 5, 'monto' => 20000]]);

    expect($textos[0])->toContain('No registrado')->not->toContain('20.000');
});

it('una venta retirada o un puesto anulado no dan monto', function (array $puesto) {
    PruebaDeFerias::repo()->definirVenta('f1', 'p5', $puesto);

    expect(avisarYLeer([['sector' => 'Sector Molino', 'numero' => 5, 'monto' => 20000]])[0])->toContain('No registrado');
})->with([
    'retirada' => [['estado' => 'vendido', 'sector' => 'Sector Molino', 'numero' => 5, 'venta' => ['montoVenta' => 20000, 'ventaRetirada' => true]]],
    'anulado' => [['estado' => 'anulado', 'sector' => 'Sector Molino', 'numero' => 5, 'venta' => ['montoVenta' => 20000]]],
]);

it('un puesto extra vendido también da su monto', function () {
    PruebaDeFerias::repo()->definirVenta('f1', 'x9', ['estado' => 'vendido', 'sector' => 'Extras', 'numero' => 9, 'esExtra' => true, 'venta' => ['montoVenta' => 15000]], 'puestos_extra');

    expect(avisarYLeer([['sector' => 'Extras', 'numero' => 9]])[0])->toContain('$ 15.000');
});

it('dos ventas con el mismo sector y número son ambiguas: no se imprime monto', function () {
    PruebaDeFerias::repo()->definirVenta('f1', 'p5', ['estado' => 'vendido', 'sector' => 'Sector Molino', 'numero' => 5, 'venta' => ['montoVenta' => 20000]]);
    PruebaDeFerias::repo()->definirVenta('f1', 'x5', ['estado' => 'vendido', 'sector' => 'Sector Molino', 'numero' => 5, 'venta' => ['montoVenta' => 30000]], 'puestos_extra');

    expect(avisarYLeer([['sector' => 'Sector Molino', 'numero' => 5, 'monto' => 20000]])[0])->toContain('No registrado');
});

it('el número se compara igual si la inscripción lo trae como texto', function () {
    PruebaDeFerias::repo()->definirVenta('f1', 'p7', ['estado' => 'vendido', 'sector' => 'Sector Molino', 'numero' => 7, 'venta' => ['montoVenta' => 12000]]);

    expect(avisarYLeer([['sector' => 'Sector Molino', 'numero' => '7']])[0])->toContain('$ 12.000');
});
```

Ajustes autorizados: todo test Feature existente que falle **solo** porque el monto ahora sale de la venta (imprimía el
monto de la inscripción) agrega `PruebaDeFerias::venderLosPuestos('<feria>', <los mismos puestosAsignados>);` justo
después de escribir la inscripción. Ninguna aserción cambia. Esperados: `VoucherCorreoTest`, `VoucherDeUnPuestoTest`,
`VoucherDisenoDelPanelTest`, `MontoNoNegativoTest`, `MontoColaTest`, `AvisoPorPuestoTest`. El commit los enumera.

Verificación: `--rojo` del archivo nuevo (falla: imprime `99.000`); verde del archivo y luego
`verificar.sh api-sincronizacion 4 'TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sincro tests/Feature/Ferias tests/Unit/Ferias'` → 0 fallos.
Commit `fix(ferias): el voucher y el correo de asignación toman el monto de la venta guardada`.

## Tarea 5 — El panel de inscritos acepta el token Sanctum con `ferias:read`

Archivos: `app/Ferias/Panel/AutorizacionDeFeria.php` (`:46-53`), nuevo `tests/Feature/Ferias/Panel/PanelConSanctumTest.php`.

Contrato: al inicio de `autorizar`, `$identidad = Auth::guard('sanctum')->user()`. Si es `FirebaseIdentity`:
`! $identidad->tokenCan(AbilitiesFerias::LEER)` o `$identidad->active !== true` o `$identidad->revoked_at !== null` ⇒
403 `sin_permiso` «No tienes permiso para operar esta feria.» (el mismo cuerpo, sin oráculo); si no, `$uid =
$identidad->firebase_uid`. Si no es `FirebaseIdentity`, el camino del ID token de Firebase de hoy. Todo lo demás
(422 por query, relectura de `usuarios`, `AccesoAFeria`, municipio) es idéntico por los dos caminos. Las rutas no cambian.

```php
<?php

declare(strict_types=1);

// tests/Feature/Ferias/Panel/PanelConSanctumTest.php — no modificar sin el arquitecto.
use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Contratos\VerificadorIdToken;
use App\Ferias\Panel\AutorizacionDeFeria;
use App\Ferias\Panel\FuncionarioDeFeria;
use App\Models\FirebaseIdentity;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;
use Tests\Fakes\IdTokenFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;

uses(RefreshDatabase::class);

const PANEL_403 = ['ok' => false, 'codigo' => 'sin_permiso', 'mensaje' => 'No tienes permiso para operar esta feria.'];

beforeEach(function () {
    config()->set('ferias.project_id', 'ferias-graneros');
    $this->repo = new RepositorioFeriasEnMemoria;
    $this->repo->usuarios = ['uVendA' => ['rol' => 'vendedor', 'activo' => true, 'feriasAsignadas' => ['fA']]];
    app()->instance(RepositorioFerias::class, $this->repo);
    app()->instance(VerificadorIdToken::class, new IdTokenFalso(['tok-firebase' => 'uVendA']));
    $this->identidad = FirebaseIdentity::create(['firebase_project_id' => 'ferias-graneros', 'firebase_uid' => 'uVendA', 'active' => true]);
    Route::get('/_prueba/sanctum/{feriaId}', function (Request $r, string $feriaId) {
        $f = app(AutorizacionDeFeria::class)->autorizar($r, $feriaId);

        return $f instanceof FuncionarioDeFeria ? response()->json(['uid' => $f->uid, 'rol' => $f->rol]) : $f;
    });
});

/** @param list<string> $abilities */
function tokenPanel(array $abilities = ['ferias:read'], ?DateTimeInterface $vence = null): string
{
    return test()->identidad->createToken('ferias-web', $abilities, $vence ?? now()->addHour())->plainTextToken;
}

it('con ferias:read el panel opera la feria asignada', function () {
    test()->withToken(tokenPanel())->getJson('/_prueba/sanctum/fA')
        ->assertOk()->assertExactJson(['uid' => 'uVendA', 'rol' => 'vendedor']);
});

it('por Sanctum el vendedor sigue sin operar la feria ajena', function () {
    expect(test()->withToken(tokenPanel())->getJson('/_prueba/sanctum/fB')->assertForbidden()->json())->toBe(PANEL_403);
});

it('sin ferias:read, o con la identidad desactivada, responde el mismo 403', function () {
    expect(test()->withToken(tokenPanel(['ferias:notify']))->getJson('/_prueba/sanctum/fA')->assertForbidden()->json())->toBe(PANEL_403);

    $token = tokenPanel();
    $this->identidad->forceFill(['active' => false])->save();
    expect(test()->withToken($token)->getJson('/_prueba/sanctum/fA')->assertForbidden()->json())->toBe(PANEL_403);
});

it('el rol se relee en cada petición aunque el token siga vigente', function () {
    $token = tokenPanel();
    $this->repo->usuarios['uVendA']['activo'] = false;

    expect(test()->withToken($token)->getJson('/_prueba/sanctum/fA')->assertForbidden()->json())->toBe(PANEL_403);
});

it('un token vencido no sirve: 401', function () {
    test()->withToken(tokenPanel(['ferias:read'], now()->subMinute()))->getJson('/_prueba/sanctum/fA')
        ->assertUnauthorized()->assertJsonPath('codigo', 'no_autorizado');
});

it('el ID token de Firebase sigue sirviendo durante la transición', function () {
    test()->withToken('tok-firebase')->getJson('/_prueba/sanctum/fA')->assertOk()->assertJsonPath('uid', 'uVendA');
});
```

Ajustes autorizados: ninguno.
Verificación: `--rojo` (falla: el token Sanctum responde 401); verde:
`verificar.sh api-sincronizacion 5 'TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sincro tests/Feature/Ferias/Panel tests/Feature/Sanctum'` → 0 fallos.
Commit `feat(ferias): el panel de inscritos acepta el token de la API con ferias:read`.

## Tarea 6 — Verificación final

Desde la raíz del worktree, cada comando con `verificar.sh api-sincronizacion final '<cmd>'`, todos exit 0:
1. `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sincro` (suite completa, 0 fallos).
2. `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh sincro --pint`.
3. PHPStan nivel 8 completo (comando de las instrucciones), 0 errores.
4. `node --test tests/js/*.test.mjs` y `PERMISOS_FRONT=/home/cesar/Dev/muni/.worktrees/vp-permisos-20261106/app/src/lib/permisos.js node --test tests/js/contrato-permisos.test.mjs` (paridad sin skip).
5. `sha256sum /home/cesar/Dev/muni/.worktrees/vp-permisos-20261106/app/src/lib/permisos.js | grep -q "$(node -e "process.stdout.write(require('./resources/contratos/permisos-ferias.json').fuente.sha256)")"`.
6. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` (salida 1 = hallazgo alto: se corrige).
7. `git diff --name-only feature/claude-api-formulario-sin-feria-20261106...HEAD` solo muestra archivos nombrados en este
   plan (incluidos los «Ajustes autorizados»); ningún cambio en `routes/`, `config/`, `phpunit.xml`, `phpstan.neon`.

## Integración con textos y formularios-admin (instrucción para quien integre, no para este constructor)

- Al integrar `feature/claude-api-textos-notificaciones-20261106`: el conflicto de `ApiAuthenticationController` se
  resuelve con `$abilities = AbilitiesFerias::para($operador);` (borra el bloque `roles_configurar` de `:100`), y
  `ConfiguracionFeriaController.php:283` pasa a `AbilitiesFerias::permite($usuario, AbilitiesFerias::CONFIGURAR)`; su
  test «el intercambio entrega ferias:configurar solo a admin y devs» cambia a «a devs y al admin con
  `gestion_ferias`». `roles_configurar` queda como tope.
- `api-formularios-admin` (no construido): reemplazar `PermisoFormularios::permite` por
  `AbilitiesFerias::permite($op, AbilitiesFerias::FORMULARIOS)` y no leer `permisos` con `in_array` crudo (pierde el alias).

## Fuera de alcance

- Cambios en el front: pasar el alcance PANEL de `apiAuth.js` a Sanctum; agregar `puestoId`, `coleccion` y `ventaId` a
  `puestosAsignados` (con eso la API dejaría de buscar por sector y número, frágil si se renombra un sector); mover la
  asignación de la inscripción a una función callable (ADR-001); test vitest que regenere el mismo JSON de permisos.
- Escribir eventos de la API en `historial` (hoy no escribe ninguno): requiere tipos nuevos en `tiposEvento.js` y un
  `origen` distinto de `funcion` en la proyección de la bitácora.
- Permiso granular para ver el RUT completo (`exportar_contacto` del plan de reportes no está en `PERMISOS`): decisión de César.
- Backfill de `municipioId`/`tenantId`, `activo` y `permisos` en los 5 usuarios de producción (runbook B4); la API no
  lo relaja en código.
- Integrar las ramas de textos y formularios-admin; tocar rutas, CORS o el catálogo público.
- Escritura de ventas desde Laravel (contrato canónico §9: no activar todavía).

PLAN_LISTO
