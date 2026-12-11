# R8 · Consulta de socios portable a Postgres — informe de construcción

Rama `feature/r8-asistente-ia-spec` · worktree `~/ai-worktrees/hefesto-r8-asistente-ia` · plan
`.superpowers/minimax/r8-pg-having/plan.md` (sellado, una tarea). Sigue al plan `r8-asistente-ia`.

## Qué quedó hecho

| Tarea | Qué se construyó | Commit |
|---|---|---|
| 1 | `app/Asistente/Fuentes/Tablas/SociosEnTabla.php`: `HAVING` y `ORDER BY` sobre la agregación, portable a Postgres | `41e8684` |
| — | Corrección del comentario de la agregación, según la observación de la revisión | `96337b3` |

Un solo archivo cambió. El test de aceptación ya lo había escrito y commiteado el arquitecto
(`tests/Feature/Asistente/SociosEnTablaPortableTest.php`, commit `a887ab3`): no se tocó.

## El diagnóstico

`app/Asistente/Fuentes/Tablas/SociosEnTabla.php:57` usaba `->having('compras', '>', 0)`, que Laravel compila a
`having "compras" > ?`. Postgres —el motor por omisión de Hefesto— **no** acepta un alias de la lista SELECT
dentro de `HAVING` (`column "compras" does not exist`); SQLite y MariaDB sí lo aceptan, y por eso la batería
anterior pasó sin dar el error.

El `ORDER BY` era el caso más traicionero: `->orderByDesc('total')` habría funcionado en Postgres (un alias
simple sí se resuelve en `ORDER BY`), pero `total` es también columna de `ventas`, y el resultado dependía de
la regla de resolución de nombres de cada motor. Se repitió la agregación también ahí, para no depender de ella.

## El patrón que decidió el arquitecto

Ninguno: el arquitecto lo dejará escrito en el plan («es una corrección de una línea de SQL en una sola
clase»). No se introdujo ningún patrón de diseño, y el escáner de patrones no finding sobre el archivo cambiado
(los BAJO que reporta están en `Asistente.php` y `AppServiceProvider.php`, que son de la rama y no de esta
tarea).

## El SQL que queda

```
select "socios"."id", "socios"."nombre", count(ventas.id) as compras, sum(ventas.total) as total
from "socios"
left join "ventas" on "ventas"."socio_id" = "socios"."id" and "ventas"."inquilino_id" = ?
where "socios"."inquilino_id" = ?
group by "socios"."id", "socios"."nombre"
having count(ventas.id) > 0
order by sum(ventas.total) desc, "socios"."id" asc
limit 5
```

`->orderBy('socios.id')` desempata para que el orden sea estable en los dos motores: sin él, dos socios con el
mismo total salían en orden arbitrario y el resultado podía variar entre corridas. No hay valores del usuario
en el SQL crudo: es una expresión fija.

## Verificaciones

Todo registrado con `verificar.sh` en `verificacion.txt`, con su código de salida real. La última corrida de
cada comando está en verde.

| Comando | Resultado |
|---|---|
| `pest tests/Feature/Asistente/SociosEnTablaPortableTest.php` (rojo, antes del código) | exit 1 — falla en `having "compras" > ?` |
| `pest tests/Feature/Asistente/SociosEnTablaPortableTest.php` (verde, después del código) | exit 0 — 6 aserciones |
| `pest tests/Feature/Asistente` | exit 0 — 87 casos, 282 aserciones, 0 fallos |
| `phpstan analyse --memory-limit=2G --no-progress` (nivel 8, vía `carga-segura`) | exit 0, sin errores |
| `pint --test app` | exit 0, sin cambios |
| `red-team-fuzzer .` | exit 0 — 0 ALTO, 0 MEDIO (59 archivos analizados) |
| `universal-pattern-detector --with-semgrep .` | exit 0 — 0 ALTO, 0 MEDIO, 7 BAJO |

Los *warnings* de PHPUnit (87 de ellos) son del `.env` que no existe en este worktree: el Dotenv avisa por cada
archivo de test. No son fallos, no los causa el cambio y salen en las pruebas ajenas igual. En este worktree la
escritura de `.env` está denegada por la protección de secretos del entorno, así que no se puede quitar el aviso
por la vía del archivo.

Los 7 BAJO del escáner de patrones están en `app/Asistente/Asistente.php` y `app/Providers/AppServiceProvider.php`
—código de la rama `r8-asistente-ia`, no de esta tarea— y el plan ya decidió que la solución no amerita patrón.
Se anotan y no se siguen.

## La revisión

`bash claude-arquitecto.sh revisar r8-pg-having` → **APROBADO** (`revision-1.md`). El arquitecto confirmó que el
código coincide con la Tarea 1, que el SQL crudo no lleva valores del usuario, que el filtro por inquilino sigue
en el join y en el `where` (sin riesgo de IDOR) y que el test de aceptación revisa el SQL generado y no solo el
resultado.

Dejó una observación menor, que no bloqueaba: el comentario decía que Postgres no resuelve el alias ni en `HAVING`
ni en `ORDER BY`, y es cierto solo en `HAVING` —en `ORDER BY` un alias simple sí se resuelve; lo que obliga a
repetir la agregación es que `total` es también columna de `ventas` y cada motor resuelve los nombres con su
propia regla. Se corrigió el comentario (`96337b3`): es un cambio de texto, no de comportamiento, y no hay test
que lo cubra porque no hay código detrás. Después de esa corrección se repitieron `pest`, `pint`, `phpstan`,
`red-team-fuzzer` y `universal-pattern-detector` para que la última marca de cada comando sea contra el árbol
final.

La cadena de la revisión cayó en Claude (opus 5.5): Gemini no está autenticado en este host y saltó.

## Lo que no se tocó (fuera de alcance)

- **Probar contra un Postgres real**: no hay Postgres en este worktree. La evidencia es el SQL que emite
  Laravel, que es lo que el test de aceptación comprueba; la comprobación de verdad en el motor queda para el CI
  de portabilidad.
- **Los otros dos archivos de fuentes** (`VentasEnTabla`, `StockEnTabla`) se revisaron por si tenían el mismo
  problema: no lo tienen. Ordenan por columnas reales y calificadas (`ventas.total`, `ventas.id`,
  `productos.nombre`), y ninguno usa `HAVING`.
- Pantallas, RAG y cualquier otro archivo.
