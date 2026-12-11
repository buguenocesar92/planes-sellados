# Plan

PROPUESTA PENDIENTE DE CÉSAR: NO CONSTRUIR hasta su autorización. Limpiar `calle_id` al anonimizar un incidente (#324). Crítica DeepSeek omitida (`ARQ_CRITICA_PLAN=0`): sin saldo. Al autorizarse se re-sella, porque la base habrá cambiado.

## Diagnóstico

- `app/Console/Commands/AnonimizarDenunciantes.php:98` (plazo) y `app/Models/Persona.php:239` (a pedido) borran contacto, RUT y persona por consulta masiva, sin eventos. Ninguna toca `calle_id`, que agregó #324.
- El filtro de `anonimizarDenunciantes()` exige que quede algún dato de contacto: un incidente ya anonimizado por una versión anterior no vuelve a entrar.
- `incidentes:reconocer-calles` vuelve a poner `calle_id` a partir de `direccion`: sin excluir los anonimizados, desharía la limpieza.
- **Límite:** ninguna de las dos borra `direccion`. Mientras siga, la calle se deduce igual; limpiar sólo `calle_id` quita el dato estructurado, no la ubicación. Qué hacer con `direccion` es otra decisión de César.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una columna más en dos actualizaciones existentes y un filtro.

## Tarea 1

- `calle_id => null` en `Persona::anonimizar()` y, en el comando, un paso propio para todo incidente `cerradosAntesDe($corte)` con `calle_id`, sin el filtro de contacto, salvo los de origen cámara (el mismo criterio que `redondearPosicionDelAfectado()`).
- `incidentes:reconocer-calles` no toca incidentes `cerradosAntesDe` del mismo corte ni los de personas anonimizadas.
- Constructor: sonnet, con `ARQUITECTO_ESTRICTO=0`. Hooks activos; sin push.

Tests de aceptación (en `tests/Feature/AnonimizarDenunciantesTest.php`, con las fábricas y el corte que ya usa ese archivo), en rojo antes del cambio:

1. Un incidente cerrado fuera de plazo con `calle_id` queda con `calle_id` nulo, aunque ya no tuviera datos de contacto.
2. Uno dentro de plazo, uno abierto y uno de cámara fuera de plazo conservan su `calle_id`.
3. `Persona::anonimizar()` deja nulo el `calle_id` de sus incidentes.
4. Tras anonimizar, `incidentes:reconocer-calles` no lo vuelve a poner.

```bash
flock /tmp/claude-1000/pesado-seg.lock /home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="Anonimiz|Calle|Persona" tests/Feature
```

## Fuera de alcance

- `direccion`, la descripción del aviso, migraciones, push, PR.

PLAN_LISTO
