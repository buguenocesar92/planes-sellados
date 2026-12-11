# Bloqueo — astro-origenes-endurecer, Tarea 1

Fecha: 2026-12-04. Constructor: Claude Sonnet (Codex sin cuota).

## Motivo exacto

El plan se contradice. La Tarea 1 exige enmascarar desde el primer `/`, `?` o `#` posterior a la autoridad
(caso de aceptación `'con ruta' => ['https://hefesto-studio.cl/api', 'https://hefesto-studio.cl/***', '/api']`).
Pero el test existente `area-cliente valida AREA_CLIENTE_ORIGENES con la misma regla`
(`tests/Feature/ApiPublica/OrigenesDelSitioTest.php:177-186`) espera el descartado **crudo**
`'https://sitio.hefesto.test/app'`, y las reglas del plan (`plan.md:28-30`) prohíben cambiar los tests existentes,
salvo quitar casos del dataset `descarta comodines, rutas, …`.

Ninguna implementación cumple las dos cosas: es la misma regla (ruta tras la autoridad) con dos salidas distintas.

## Estado

- Implementación de la Tarea 1 hecha en `app/Support/ApiPublica/OrigenesDelSitio.php`, **sin commit** (junto con el
  test sin commit). No se registró verde con `verificar.sh`.
- Corrida del `<PEST>` literal (fuera de `verificar.sh`, solo para diagnóstico): 61 pasan, 1 falla. Pasan los 11 casos
  del enmascarado y el test de log nuevos.

## Error literal

```
FAILED  Tests\Feature\ApiPublica\OrigenesDelSitioTest > it area-cliente v…
  Failed asserting that two arrays are identical.
   Array &0 [
       0 => 'http://sitio.hefesto.test',
  -    1 => 'https://sitio.hefesto.test/app',
  +    1 => 'https://sitio.hefesto.test/***',
   ]

  at tests/Feature/ApiPublica/OrigenesDelSitioTest.php:185
  ➜ 185▕         ->and($area['origenes_descartados'])->toBe(['http://sitio.hefesto.test', 'https://sitio.hefesto.test/app']);

  Tests:    1 failed, 61 passed (147 assertions)
```

## Lo que hace falta del arquitecto

Que el plan autorice cambiar la expectativa de `:185` a `'https://sitio.hefesto.test/***'` (es la consecuencia
directa del criterio de la Tarea 1) y se vuelva a sellar. Con eso la Tarea 1 queda en verde sin tocar el código.

## Nota para la revisión

Para que `https://x.cl/?token=…` dé `https://x.cl/?***` (lo que pide el dataset) y no `https://x.cl/***`, la
implementación conserva una `/` sola cuando la sigue `?` o `#`. Es una interpretación del criterio «desde su primer
`/`, `?` o `#`», que tal cual daría `https://x.cl/***`: lo decide el dataset.
