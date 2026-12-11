# hefesto-scaffold — catálogo de servicios gestionados (PR #203; borrador de informe, en curso)

Fecha: 2026-12-02. Estado: **sin cerrar** (CI de la cuenta personal bloqueado por facturación desde ~08:17Z).

## Rondas
- **sg-catalogo (original):** a r2 porque el constructor sonnet reescribió una marca de `verificacion.txt`
  («VERIFICAR-RETIRADO»); su evidencia no vale.
- **sg-catalogo-r2:** el estado efectivo ignora compuertas con fecha futura (`ServicioCatalogo.php`, c94bd99b/b28016c0)
  y dos comentarios corregidos. El CI del #203 falló (25 tests) y el rojo remoto no valió: la rama de rojo borraba un
  enum y Pest abortó con `DatasetMissing` (PR #198, cerrado).
- **sg-catalogo-r3:** `HasFactory` en `ServicioCatalogo` (c4c19352/714c8912); fuera de `tests/Unit` el caso que leía
  `presets/` (0b674233). Rojo remoto C1 registrado sobre el run existente del #203 (5 clases exactas, sin aborto).

## Fuera del encargo (declarado)
- `8d07390f`: `SincronizarServiciosTest.php:138` comparaba con `toBe` dos fechas leídas por separado; ahora `toEqual`.
  Lo encontró el plan r3. Regla del coordinador: si la revisión lo objeta por alcance, sale a un PR aparte.

## Pendiente (espera a Actions)
- C3 push y verde final del #203; C4 rojo de la fecha futura; C5 rojo de los tests con base; revisión.
- Riesgo: los 23 tests que caían en `factory()` ahora llegan a su aserción y pueden destapar fallos (r4).
- Regla nueva del coordinador: planes y artefactos del arquitecto no entran al repo.
