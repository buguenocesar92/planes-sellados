**Revisión ronda 2 — `desplegar-comando-b`**

Los cuatro ítems de la ronda 1 quedaron corregidos y no encontré defectos nuevos en el diff incremental. Contrasté el commit `2a6f446` con `scripts/hefesto-desplegar.sh` completo, los tests nuevos y `verificacion.txt`; no ejecuté nada.

**Ítems de la revisión anterior**

1. **Par age evaluado en la rama destino — corregido.** `solo_preparar` vuelve a llamar a `comprobar_par` después de `iniciar_tx` (`scripts/hefesto-desplegar.sh:183-194`).
   - Los rechazos pasan por `salir`, que deshace y vuelve a la rama de inicio sin tocar ninguna mitad.
   - Si el par coincide, sale `sin_cambios` y publica.
   - `TX_RESTAURAR` y `TX_BORRAR` se llenan solo cuando de verdad se genera (`:196-197`).
   - Antes de escribir el `.age.pub` se deriva la pública desde sops y se exige que sea igual a la generada (`:207-209`).
   - El test 24 es el pedido, y en el bloque rojo fallaba justo en `sin_cambios`.

2. **Guarda de motor e `ISLA_MANUAL` desde otra rama — corregido.** `proyecto` repite `comprobar_gestion` y `comprobar_graduacion` tras `iniciar_tx` (`:313-322`).
   - `existia` se recalcula con el estado de `desplegar/<slug>` antes de llenar las listas de deshacer.
   - El test 25 es el pedido; en rojo salía 0 con `creada`, que era el defecto descrito.

3. **«Exactamente una línea» — corregido.** `:149` exige además `wc -l` igual a 1, así que se rechaza tanto el archivo sin salto final como el que trae una línea vacía de más. El test 10 ganó solo ese caso y en rojo fallaba por él.

4. **`1..35` contra `1..34` — corregido.** Quedó anotado en `reporte.md:9`; `tests/hefesto-esquemas.bats` no se tocó.

**Evidencia**

- El rojo de la corrección falla exactamente en 10, 24 y 25, y el verde da 25 de 25.
- Se volvieron a correr todos los comandos de las tareas 1 a 4 y los dos escáneres, todos con `exit=0`.
- `COMPUERTA_SUITE_OK 11 rojos conocidos` está dentro de su bloque.
- gitleaks pasa de 769 a 770 commits, coherente con el commit nuevo.
- `1..25` y `1..73` difieren del plan (23 y 71) solo por los dos tests que pidió la ronda 1.

**Seguridad y alcance**

- La privada age sigue viajando solo por la tubería de `derivar_publica`, con `2>/dev/null` en los dos extremos.
- No hay secretos en el código, y sigue habiendo un único `mktemp` y ninguna ruta `/tmp`.
- El commit toca solo `scripts/hefesto-desplegar.sh` y `tests/hefesto-desplegar.bats`.

**Observación no bloqueante**

En `proyecto`, la existencia de `islas/<slug>.age.pub` (`SIN_PREPARAR`, `:306`) y la lectura de `islas/_presets.yml` (`:302`) siguen evaluándose en la rama de partida. Solo importa si `desplegar/<slug>` ya existe sin el `.age.pub` que sí está en la rama de partida: la isla se generaría en una rama sin su pública. No pierde claves ni salta guardas; conviene cerrarlo en `desplegar-comando-2`.

VEREDICTO: APROBADO
