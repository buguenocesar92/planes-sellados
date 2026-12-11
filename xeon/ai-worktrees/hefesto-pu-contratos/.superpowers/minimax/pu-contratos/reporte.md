# Reporte de construcción — `pu-contratos`

Rama `feature/pu-contratos` (base `origin/develop` @ `a62d497a`), worktree
`/home/cesar/ai-worktrees/hefesto-pu-contratos`.

## Qué se hizo

| Tarea | Qué | Verificación |
|---|---|---|
| 1 | `schemas/orden/v1.schema.json` — orden de alta (`hefesto.orden/v1`) | rojo + verde en `verificacion.txt` |
| 2 | `schemas/orden-resultado/v1.schema.json` — sobre de resultado | rojo + verde |
| 3 | `schemas/estado-nodo/v1.schema.json` — informe del nodo | rojo + verde |
| 4 | `schemas/aceptacion/v1.schema.json` — registro de aceptaciones + `$defs.referencia` | rojo + verde |
| 5 | `schemas/derechos/v1.schema.json` — derechos, tramo, pedido, consumo y rechazo | rojo + verde |
| 6 | `packages/hefesto-php/src/Core/Entitlements/` — interfaz `Entitlements` y `LocalEntitlements` | Pest + PHPStan nivel 8 |

Cada tarea lleva su propio commit local, con el mensaje del plan y sin atribución
a IA.

## Decisiones dentro del alcance

- **Un commit por tarea.** El comando que da el plan (`git commit --only -- <rutas>
  -m "…"`) deja el `-m` después de `--`, que git lee como rutaspec y falla. Se
  corrió como `git commit --only -m "…" -- <rutas>`, que es lo mismo.
- **`$defs` por esquema, sólo las que usa.** La regla del plan dice que cada
  esquema es autocontenido y define «lo que use»; la lista de ocho nombres es
  el vocabulario común, no una lista obligatoria por esquema. Cada esquema
  declara los suyos (por ejemplo, `orden-resultado` no usa `fecha_utc` y no la
  declara).
- **Ajv `strict` intacto.** Ningún esquema bajó `strict`. Los subesquemas que
  usan `properties`/`required` declaran `"type": "object"` y redeclaran en
  `properties` las claves que exigen en `required`; los nulables van con
  `anyOf: [{…}, {"type": "null"}]`. Sin `"format"` y sin `type` unión.

## Lo que quedó fuera y por qué

Las **Tareas 7 y 8** (catálogo de productos y estado efectivo) **no** se
hicieron: dependen de #155, que sigue abierto y no está en `origin/develop`.
El motivo exacto y el estado verificado están en `bloqueo.md`. No se fusionó,
no se rebasó, no se hizo cherry-pick y no se cambió de rama.

## Desviación del plan corregida

El test de `derechos` traía un ULID de un carácter más que el del plan
(`…Y5Z6ZL` en vez de `…Y5ZL`). Se corrigió al literal del plan y se volvió a
correr la verificación; el commit de la Tarea 5 se enmendó.

## Lo que va a decir la compuerta de entrega, y por qué está bien

`comprobar-entrega.sh` va a marcar **«Tarea 7 sin verificación en verde»** y
**«Tarea 8 sin verificación en verde»**. Es lo esperado: esas tareas no se
hicieron porque dependen de #155, y el plan dice que el rebase lo hace el
orquestador cuando #155 esté fusionado. No se registró una marca verde falsa
para taparlo: la compuerta existe justo para que eso no pase.

## Comprobaciones que no pide el plan, pero se hicieron

- La suite completa del paquete `hefesto-php` (no sólo el archivo nuevo):
  **1057 pruebas en verde**, 17 en rojo que son exactamente las de
  `EntitlementsTest` con la implementación movida para el rojo del TDD. El
  resto del paquete no se rompió.
- El esquema, la ejemplo y el README de cada pieza, comparados **carácter a
  carácter** contra los bloques literales del plan: idénticos.
- Un barrido de ideogramas CJK y de espacios finales en todo lo nuevo: limpio.

## Detalle menor

El test del plan «report es idempotente y acepta de cero a la cantidad del
tramo» sale **risky** en Pest (no hace aserciones: usa `throwsNoExceptions()`).
No es un fallo y la salida del comando es 0; se deja como el plan lo escribió.

