# Privacidad: el inventario de datos personales ya recorre el modelo entero

**Fecha:** 2026-12-09 · **Repo:** `Hefesto-spa/hefesto-soporte-supabase-odoo`
(`/home/cesar/Dev/personal/mvp/hefesto-soporte-supabase-odoo`)
**Commit:** `83459c8` en la rama `fix/privacidad-registro-inventario-20261209`
(worktree `/home/cesar/ai-worktrees/privacidad-registro-soporte-20261209`, base `fcf9fcf`).
Sin push, sin PR, sin merge.

## El hallazgo

El comentario de `lib/privacidad.ts` prometía que «la prueba falla si mañana
aparece un campo nuevo», pero la comprobación se derivaba de `customers[0]`
únicamente. El resto de las colecciones del modelo no se recorría, así que los
campos con dato personal que solo viven ahí no se comprobaban: la puerta no
controlaba lo que decía controlar. La prueba tampoco detectaba una colección
nueva, y la puerta de salida era la más fácil: bastaba con declarar el campo
nuevo en el sistema `respaldo` para que el control pasara.

## El inventario recorrido

La prueba deriva el inventario del **modelo entero**, no de una sola colección.
El estado de prueba pasa por **todas** las ramas de `mutate` (cliente,
responsable, contrato, ticket, asignación, prioridad, conversación, tiempo,
anulación, resolución, cierre, reapertura, artículo y configuración), porque
una rama sin recorrer deja campos que el kit sí escribe (`voidReason`,
`reopenedAt`, `closedAt`) sin declarar nunca.

**9 colecciones recorridas** (con todos sus elementos, no solo el primero):

`customers` · `contracts` · `agents` · `tickets` · `tickets.messages` ·
`tickets.timeEntries` · `tickets.history` · `articles` · `audit`

**94 rutas de campo** en total. De ellas, **37 guardan dato personal**
(sensible o no), distribuidas en 7 sistemas:

| Sistema | Base legal | Campos personales |
| --- | --- | --- |
| `clientes` | Ejecución de un contrato | 5 (`customers.*`) |
| `tickets` | Ejecución de un contrato | 17 (`tickets.*` y lo que cuelga de un ticket) |
| `responsables` | Interés legítimo del responsable | 2 (`agents.*`) |
| `contratos` | Ejecución de un contrato | 3 (`contracts.*`) |
| `configuracion` | Interés legítimo del responsable | 3 (`settings.*`) |
| `articulos` (nuevo) | Interés legítimo del responsable | 3 (`articles.*`) |
| `bitacora` | Interés legítimo del responsable | 4 (`audit.*`) |
| `respaldo` | Ejecución de un contrato | 37 (copia el estado entero) |

Reglas que hacen el control difícil de esquivar:

- **Fallo cerrado.** Todo campo que no esté en el catálogo cerrado de campos
  técnicos (claves, fechas, plazos, importes, banderas) se trata como dato
  personal. Un campo nuevo obliga a declararlo o a decir explícitamente que no
  guarda dato personal.
- **Un dueño por colección.** Cada campo se declara en el sistema dueño de la
  colección a la que pertenece (`articulos` para `articles.*`, etc.). Así el
  dato de una persona no queda con una base legal ajena: el identificador del
  cliente y el del contrato van con la base del contrato, y la ficha del equipo
  con el interés legítimo.
- **El respaldo es la única excepción**: copia el estado entero, así que declara
  los 37 campos personales.

## Las rutas declaradas (antes faltaban 9)

| Ruta | Sistema | Base legal |
| --- | --- | --- |
| `tickets.customerId` | `tickets` | Ejecución de un contrato |
| `tickets.contractId` | `tickets` | Ejecución de un contrato |
| `tickets.agentId` | `tickets` | Ejecución de un contrato |
| `tickets.timeEntries.agentId` | `tickets` | Ejecución de un contrato |
| `tickets.timeEntries.voidReason` | `tickets` | Ejecución de un contrato |
| `contracts.customerId` | `contratos` | Ejecución de un contrato |
| `articles.title` | `articulos` (nuevo) | Interés legítimo del responsable |
| `articles.category` | `articulos` (nuevo) | Interés legítimo del responsable |
| `articles.body` | `articulos` (nuevo) | Interés legítimo del responsable |

Además, `respaldo` pasó de 11 a 37 campos (copia el estado entero) y
`docs/PRIVACIDAD.md` se actualizó con la tabla y las reglas.

El revisor señalaba `tickets.customerId`, `articles.title`, `articles.body` y
`articles.category`; el inventario encontró cinco rutas más
(`tickets.contractId`, `tickets.agentId`, `tickets.timeEntries.agentId`,
`tickets.timeEntries.voidReason`, `contracts.customerId`).

## Rojo y verde (códigos de salida reales)

**ROJO** — registro original (`fcf9fcf`) con la prueba nueva:

```
node --test tests/privacidad.test.mjs   →  exit 1
# tests 18   # pass 13   # fail 5
not ok 3  toda coleccion del modelo tiene un sistema dueno declarado
        → 'el sistema dueno "articulos" de la coleccion "articles" no existe en el registro'
not ok 4  todo campo personal del modelo queda declarado en el sistema dueno de su coleccion
        → 'el campo personal "contracts.customerId" no esta declarado en el sistema "contratos"'
not ok 5  cada sistema declara exactamente los campos personales de su coleccion
not ok 6  el respaldo declara todos los campos personales del modelo
not ok 18 regresion: el control no se satisface solo con el respaldo
        → '"contracts.customerId" solo esta en el respaldo: no basta'
```

**VERDE** — con el registro completo:

```
node --test tests/privacidad.test.mjs   →  exit 0   (# tests 18, # pass 18, # fail 0)
node --test "tests/**/*.test.mjs"        →  exit 0   (# tests 111, # pass 111, # fail 0)
npx tsc --noEmit                         →  exit 0
npx eslint lib tests                     →  exit 0   (0 errores; 1 aviso preexistente en tests/odoo-csv.test.mjs)
```

El rojo se comprobó **revirtiendo solo `lib/privacidad.ts`** y dejando la
prueba nueva: el control detecta el arreglo ausente.

## Regresión cubierta

Tres casos nuevos, con estado alterado **solo dentro de la prueba** (el modelo
de producción no se toca):

1. Un campo personal nuevo en una colección registrada (`agents.telefono`) →
   el control lo detecta como no declarado.
2. Una colección nueva (`encargos`) → el control la detecta y no tiene sistema
   dueño hasta que se declare.
3. Declarar el campo solo en `respaldo` no basta: el sistema dueño lo exige.

## Escáneres (en 0)

| Escáner | Salida |
| --- | --- |
| `red-team-fuzzer .` | exit 0 — 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | exit 0 — 0 ALTO, 0 MEDIO, 1 BAJO (olor preexistente en `app/page.tsx`, archivo no tocado) |
| `gitleaks detect --source .` | exit 0 — 34 commits, no leaks |

## Lo pendiente

1. **Falta integrar el commit `83459c8` en la rama del Grupo B**
   (`feature/minimax-transformacion-grupo-b-soporte-20261208`). Se commiteó en
   un worktree propio para no pisar el carril vivo (ver abajo). Quien cierre
   ese carril debe hacer `git cherry-pick 83459c8` o fusionar la rama.
2. **El carril del Grupo B sigue vivo** sobre el checkout principal de
   `hefesto-soporte-supabase-odoo` (marcador `sesion` de `cesar@xeon-x99`,
   rama `feature/minimax-transformacion-grupo-b-soporte-20261208`; su proceso
   ya no existe pero el carril sigue escribiendo: al momento de este informe
   tenía modificados `app/page.tsx`, `tests/contraste.test.mjs`,
   `tests/interfaz.test.mjs`, `tests/backup_restore.bats` y
   `tests/respaldo.test.mjs`). Por eso el trabajo se hizo en
   `~/ai-worktrees/privacidad-registro-soporte-20261209`: **el checkout del
   Grupo B no se tocó** y su marcador de sesión quedó intacto.
3. **La regla de "campo nuevo" es nominal, no semántica.** Un campo con dato
   personal cuyo nombre no esté en el catálogo técnico se trata como personal
   (fallo cerrado), pero un campo con un nombre técnico que en realidad guarde
   un dato personal (por ejemplo `notes2` con un RUT) pasaría como técnico
   solo si se añadiera su nombre al catálogo técnico. Es un catálogo que hay
   que mirar al declarar un campo nuevo.
4. **El resto del módulo de privacidad quedó igual**: `comoSeBusca()` sigue
   siendo una función pública sin interfaz `DescribeComoSeBusca`, sin búsqueda
   por RUT, con el mismo texto; las bases y categorías siguen saliendo del
   vocabulario cerrado de `hefesto/laravel-shared` (etiquetas verificadas una
   a una contra `BaseLicitud.php` y `CategoriaDato.php`); `GET /v1/privacidad`
   no existe en este kit y no se agregó ni se quitó.
