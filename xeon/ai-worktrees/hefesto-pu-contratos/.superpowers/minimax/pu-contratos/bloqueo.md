# Bloqueo: las Tareas 7 y 8 esperan a que #155 llegue a develop

**Motivo exacto (el del plan, sin cambios):** las Tareas 7 y 8 dependen de #155
(fábrica F1, `origin/feature/fabrica-f1-catalogo`, PR
https://github.com/buguenocesar92/hefesto-scaffold/pull/155). La comprobación de
precondición del plan **no** pasa en esta rama:

```
$ git cat-file -e HEAD:schemas/catalogo-modulos/v1.json && git cat-file -e HEAD:schemas/catalogo-modulos/v1.schema.json
fatal: ruta 'schemas/catalogo-modulos/v1.json' no existe en 'HEAD'
```

Salida distinta de 0: `schemas/catalogo-modulos/**` no existe en
`origin/develop` (cabeza `a62d497a`), que es la base de `feature/pu-contratos`.

## Estado verificado el 1 de diciembre de 2026

| Dato | Valor |
|---|---|
| PR #155 | `OPEN`, base `develop`, cabeza `feature/fabrica-f1-catalogo` @ `976461c3` |
| `origin/develop` | `a62d497a` (la base exacta de esta rama) |
| `schemas/catalogo-modulos/v1.json` en `origin/develop` | no existe |
| Rebase de `feature/pu-contratos` sobre `origin/develop` | pendiente del orquestador |

## Qué se hizo y qué no

- **Hecho y verificado:** Tareas 1 a 6 (los cinco esquemas JSON con sus ejemplos
  y tests, y la interfaz `Entitlements` del núcleo PHP con su implementación
  local). Cada una con su rojo y su verde registrados en `verificacion.txt`.
- **No hecho, por diseño del plan:** las Tareas 7 (`hefesto.catalogo-productos/v1`)
  y 8 (estado efectivo del catálogo). Sus tests leen
  `schemas/catalogo-modulos/v1.json` y replican los patrones de
  `schemas/catalogo-modulos/v1.schema.json`, que no están en esta rama.
- **No se hizo a propósito:** no se fusionó, no se rebasó, no se hizo cherry-pick
  de #155 ni de ninguna otra rama, y no se cambió de rama. El constructor no
  trae los archivos de otra rama a esta: el rebase lo hace el orquestador
  cuando #155 esté fusionado, para que el conflicto (si lo hay) se resuelva
  una sola vez y en un solo lugar.

## Qué falta para cerrar

1. Que #155 se fusione a `develop`.
2. Que el orquestador rebase `feature/pu-contratos` sobre `origin/develop`.
3. Ejecutar las Tareas 7 y 8 tal como están escritas en el plan: los archivos
   `schemas/catalogo-modulos/v1.json`, `schemas/catalogo-modulos/v1.schema.json`
   y `schemas/test/catalogo-modulos.test.mjs` tienen que estar en el árbol de
   esta rama para que `npm test` los incluya.

Nada de esto invalida las Tareas 1 a 6, que quedan completas y verificadas.
