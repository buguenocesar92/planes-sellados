# Plan 1b: la venta desde el cliente solo crea puestos de la grilla real, con el mapa plano `topes_sector` (costo fijo)

Decisión de César del 2026-11-24 (opción B, vía dev-b4): el servidor escribe en la feria un mapa `slug → {total, nombre}` y la regla de creación del puesto lo consulta con costo fijo, sin recorrer sectores. Se hace backfill de las ferias existentes. El despliegue va coordinado: **primero las funciones y el backfill, después las reglas**.

Antecedente: el intento anterior, que recorría `sectores` en las reglas, agotó el tope de 1000 expresiones. La evidencia y los guiones de medición están en `/tmp/ai-worktrees/vp-grilla-rango/.superpowers/minimax/grilla-en-rango/` (`bloqueo.md`, `mediciones/`, `propuesta-v3.patch` con un test de 14 casos que **se reutiliza**).

Rama: `hotfix/claude-grilla-mapa-20261124`, desde `develop` (que ya trae #152). Worktree: `/tmp/ai-worktrees/vp-grilla-mapa`. El PR va a `develop`.

Reglas de trabajo:
- Emuladores aislados: comprobar que los puertos estén libres; si no, usar una copia de la config fuera del repo (sirve el `reglas.sh` de las mediciones). Nunca matar procesos ajenos y apagar los propios.
- Recopiar el código compartido después de editar `src/lib` y comprobar con `--verificar`.
- No editar `CHANGELOG.md`.
- Commit por tarea con `--only`, en español y sin atribución a IA.
- Los fixtures que venden ids fuera de la grilla se corrigen para que la feria del fixture tenga su `topes_sector` (o un helper del entorno de tests que lo calcule con la misma función del servidor) y ids reales. **Nunca** se debilita la regla. Todos se listan en el commit.

## Diagnóstico

- `app/firestore.rules:464-477`: `idDeGrilla` y `puestoNuevoDeGrilla` no comprueban que el sector exista ni que el número quede en rango. La venta del cliente (`registrarVentasConCupo`, `app/src/hooks/useFirestore.js:2018`) crea `ferias/{f}/puestos/{id}`.
- El servidor ya valida esto con `puestoDeGrilla` (`app/src/lib/grillaPuestos.js:67-85`, copiado a `functions/compartido`). El slug es `slugSector` (`:53-55`) y sin sectores se usa `SECTORES_POR_DEFECTO` (`sectoresEfectivos`, `:48-50`).
- Hay triggers `onDocumentWritten("ferias/{feriaId}")` (`functions/src/index.js:215`): es el patrón para reaccionar a cambios de la feria.
- En producción: la feria activa tiene 5 sectores, otra (inactiva) tiene 11, y hay nombres con tilde, Ñ y espacio final (por ejemplo «BORGOÑO »). `lower()` de las reglas solo baja ASCII, así que **el slug no se calcula en las reglas**: viene del mapa.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un dato derivado (una proyección) que mantiene un trigger, con el patrón que el repo ya usa en los resúmenes.

## Tarea 1 — `topesSector(sectores)` (lib pura, compartida): mapa plano por NOMBRE exacto

Ajuste de César del 2026-11-24: en las reglas no se transforma texto (nada de `lower()`, regex ni normalización), y la búsqueda es directa por corchetes. La clave del mapa es **exactamente** el string UTF-8 que el cliente pone en el campo `sector` del puesto, es decir, `sector.nombre` tal cual: con mayúsculas, tildes, Ñ y espacios finales. El valor es `{total, prefijo}`, donde `prefijo` es **byte a byte** el prefijo que la app pone en el id del puesto (`${prefijo}_${numero}`).

Archivo: `app/src/lib/grillaPuestos.js`, con la función exportada y copiada al compartido.

```js
/** Mapa nombre exacto del sector → { total, prefijo } de la grilla efectiva (sin sectores: la grilla por defecto). */
export function topesSector(sectores) {}
```

El `prefijo` se calcula con **la misma función que usa el código real del cliente para armar los ids de la grilla**: hoy es `slugSector` y el generador de `grillaPuestos.js:35-45`. Hay que verificar que ese es el generador que usa la pantalla de venta (`GestionPuestos` y `registrarVentasConCupo`). Si la pantalla arma los ids con otro código, el prefijo sale de ese código.

Datos reales de producción (solo lectura, 2026-11-24):
- hay 50 nombres de sector distintos, 22 con tilde, Ñ o espacios al final (por ejemplo `'BORGOÑO '`, `'GASTRONOMÍA '`, `'JUEGOS INFLABLES  '`, `'Calle Jose Manuel cousiño'`);
- en la feria activa, los 719 puestos vendidos cumplen `id == slugSector(sector) + "_" + numero`;
- hay nombres distintos con el mismo slug (`'INTERIOR PLAZA '` y `'Interior Plaza '`). Con la clave por nombre exacto no chocan.

Test `app/tests/unit/topesSector.test.js` (escribirlo primero). Casos:
1. Molino 20 y Tranque 5 → `{ "Sector Molino": {total:20, prefijo:"molino"}, "Sector Tranque": {total:5, prefijo:"tranque"} }`;
2. sin sectores → el mapa de `SECTORES_POR_DEFECTO`;
3. los nombres reales `'BORGOÑO '`, `'GASTRONOMÍA '`, `'JUEGOS INFLABLES  '`, `'Calle Jose Manuel cousiño'`, `'INTERIOR PLAZA '` e `'Interior Plaza '` son claves exactas, cada una con el prefijo que da el generador real del cliente;
4. **paridad con el código REAL del cliente**:
   - para una feria de 12 sectores, con esos nombres reales y con Molino y Tranque, generar la grilla con el mismo generador que usa la pantalla de venta;
   - para cada puesto generado, `mapa[p.sector]` existe, `p.numero <= mapa[p.sector].total` y `p.id === mapa[p.sector].prefijo + "_" + p.numero`;
5. paridad con `puestoDeGrilla` (servidor): `puestoDeGrilla(sectores, id) !== null` si y solo si, para el sector `s` del resultado, `mapa[s].prefijo + "_" + n === id` y `n <= mapa[s].total`.

Verificación: `cd app && npx vitest run tests/unit/topesSector.test.js` y `node functions/scripts/copiarCompartido.mjs --verificar`.

## Tarea 2 — Trigger que mantiene `topes_sector`, más una callable de backfill solo para devs

- `functions/src/grilla/mantenerGrilla.js`, exportado en `index.js`:
  - `onDocumentWritten("ferias/{feriaId}")`: si la feria existe y `topesSector(after.sectores)` difiere de `after.topes_sector`, escribe **solo** `{topes_sector}` con Admin SDK (`update`);
  - si es igual, no escribe (evita el bucle);
  - en un delete, no hace nada.
- Callable `adminRecalcularGrillaSectores` (con las mismas opciones de App Check y MFA que las demás callables admin):
  - solo `devs` (`autorizar(perfil, "editar_matriz")`);
  - recorre **todas** las ferias y escribe `topes_sector` donde falte o difiera;
  - devuelve `{revisadas, actualizadas}`;
  - es idempotente.
- Script de backfill `app/functions/scripts/backfillGrillaSectores.mjs`, para el runner con credenciales de Admin del proyecto:
  - hace lo mismo que la callable;
  - tiene `--dry-run`;
  - imprime solo conteos e ids de feria, nada de datos personales.
  - Documentarlo en `docs/deploy-produccion.md` (sección nueva «Grilla de sectores: despliegue coordinado»): 1) desplegar funciones; 2) correr el backfill (o la callable) y verificar `actualizadas`; 3) recién entonces desplegar las reglas.
- Test de integración `app/functions/tests/integracion/grillaSectores.test.js` (emulador). Casos:
  1. la callable con devs llena el mapa de dos ferias sin él y devuelve `{revisadas: 2, actualizadas: 2}`; repetirla da `actualizadas: 0`;
  2. la callable con admin → `sin_permiso`;
  3. el handler del trigger, invocado con un evento sintético before/after como hacen los tests de resúmenes, escribe el mapa cuando cambian los sectores y no escribe cuando el mapa ya calza.

## Tarea 3 — Reglas: el cliente no escribe el mapa, y la creación del puesto lo consulta

- En `ferias/{id}` (create y update desde el cliente): `topes_sector` no puede venir en el create ni cambiar en el update. Agregarlo al chequeo de claves intactas, como `sectoresDelServidorIntactos`.
- Reemplazar `idDeGrilla` por la consulta directa al mapa en `puestoNuevoDeGrilla`. Costo **fijo**, sin transformar texto:
  ```
  let topes = get(rutaFeria(feriaId)).data.get('topes_sector', null);   // el mismo get de la feria que ya hace la evaluación
  topes != null && d.sector is string && d.sector in topes
    && d.numero is int && d.numero >= 1 && d.numero <= topes[d.sector].total
    && puestoId == topes[d.sector].prefijo + '_' + string(d.numero)
  ```
  Ajustar la sintaxis a la que acepte el emulador, sin agregar `lower()`, `replace()` ni `matches()` sobre el sector o el id. Una feria **sin** `topes_sector` niega la creación: por eso el backfill va antes que las reglas.
- Corregir los comentarios de `:469-470` y `:1393` (`puestos/extra_x` ya no lo crea cualquiera).

Test `app/tests/reglas/grillaEnRango.rules.test.js`: partir de `propuesta-v3.patch` (sus 14 casos), adaptado a una feria con `topes_sector`. Casos obligatorios:
1. dentro de rango → permitido; `total+1` → denegado; `0` → denegado; un sector inexistente (`extra_1`) → denegado; `sector` distinto del nombre del mapa → denegado;
2. devs fuera de rango → denegado;
3. feria sin `topes_sector` → denegado;
4. el cliente no puede escribir ni cambiar `topes_sector` (admin y devs) → denegado;
5. regresiones: liberar (delete), anular con código y vender por lote dentro de rango → permitido.

Test de **presupuesto** `app/tests/reglas/grillaPresupuesto.rules.test.js`, con el método de `mutacionesPresupuesto.rules.test.js` y el puesto **sin documento previo** (creación real):
- feria con **11 sectores**, con nombres con tilde, Ñ y espacio final;
- vender un puesto del **último** sector debe dejar el mismo margen (±1) que vender uno del primero: es la prueba del costo fijo;
- el margen de la venta de la app y del lote de 10 tiene que quedar **≥ los pisos actuales del repo**, sin bajarlos.

Verificación: la suite **completa** de reglas en verde con el emulador aislado.

## Verificación final

- `cd app && npm run test:unit` en verde.
- Funciones: `grillaSectores.test.js` y los tests de venta (`registrarVenta`) en verde.
- Suite completa de reglas en verde.
- `copiarCompartido --verificar` → 0, y `npm run build` → 0.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` sin altos ni medios.

## Fuera de alcance

- La venta por servidor, que ya valida la grilla.
- Crear ferias desde plantilla: el trigger cubre su mapa sin tocar la callable.
- Correr el backfill en producción, que lo hace la sesión coordinadora siguiendo el runbook.
- La sesión persistente.

PLAN_LISTO
