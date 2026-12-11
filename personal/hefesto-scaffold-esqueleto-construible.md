# hefesto-scaffold — esqueleto-construible (PR #262) aprobado y fusionado

Fecha: 2026-12-10. Rama `fix/esqueleto-construible` → `develop`, merge `4939fe2a` (merge normal, rama conservada).

## Qué cerró
- Revisión 4 (CAMBIOS) del slug original, tres ítems:
  1. CI rojo: era `composer audit --no-dev` por avisos de `laravel/framework <13.46.0` (9-dic), ajenos a la rama.
     Se integró develop (`f61ce626`, Laravel 13.46) en `cdd84173`; el lock difiere de develop solo en
     `content-hash` y `platform` (`ext-pdo_mysql`). Trampa: con la API de GitHub activa, Composer 2.11.4 reescribe a
     SSH el `source.url` de los paquetes privados; se regeneró con `use-github-api: false` en un COMPOSER_HOME temporal.
  2. Verde de la Tarea 6 sin explicación: el Composer del Xeon pasó de 2.8.9 a 2.11.4 a las 15:28:48 (calculan
     distinto el content-hash; 2.8.9 rechaza hasta el lock de develop) y los dist privados entraron a la caché a las
     15:30:31. El candado ahora dice qué Composer lo juzgó (`7ab76987`).
     Hueco real corregido (`9b3650c5`): la sonda solo leía metadatos (`show --available`); ahora baja el dist con
     `create-project` a host fijo, versión validada, caché propia, plazo, y la salida del fallo va redactada.
  3. Suite completa: cubierta por `ci-github.sh` sobre `9b3650c` (14 checks, 12 verdes, 2 de release omitidos).
- Slugs: r2 abandonado (error del plan en el lock), r3 construyó el código, r4 rehízo la evidencia (el plan r3 pasaba
  dos rutas a `universal-pattern-detector`, que acepta una).
- Revisión Opus del r4: APROBADO (`.superpowers/minimax/esqueleto-construible-r4/revision-1.md`).

## Pendiente / fuera de alcance
- Avisos de `laravel/mcp` (dev): el CI audita `--no-dev`.
- Límite conocido: la sonda prueba solo `hefesto/laravel-shared`.
