# Revisión 2 — slug `refactoring-guru-arquitecto`

**Revisores**: 2 subagentes MiniMax en paralelo (cumplimiento/verificación,
correctitud/seguridad, y skill/coherencia). Sin envío del diff a proveedores
externos, por decisión de César el 2026-10-27.

**Veredicto**: CAMBIOS → corregido. Los dos bloqueantes eran reales y ya no
existen; el resto quedó verificado.

## Bloqueantes corregidos

1. **Un mismo smell con dos umbrales vivos.** La regla que el arquitecto cita
   dice "más de 50 líneas", pero la rama de PHP/TS del detector usaba `> 55` y
   la de Python `> 50`, en el mismo archivo. Un método de 51-55 líneas no se
   reportaba. Ahora ambas ramas usan `UMBRAL_LINEAS_METODO`, en el detector
   principal y en el secundario.
2. **El script secundario seguía con el bug del ítem 8 de la ronda 1.** Juzgaba
   `LARGE_CLASS` solo por el número de dependencias y producía el motivo falso
   "la clase referencia 0 dependencias" sobre una clase con 7. Ahora separa el
   tamaño (`LARGE_CLASS` → Extract Class, > 350 líneas o > 20 métodos) del
   acoplamiento (`HIGH_COUPLING` → Facade, ≥ 6 dependencias), igual que el
   detector principal.
   **Verificado con el mismo archivo en los dos detectores** (PHP de 391 líneas,
   76 métodos, 7 dependencias): ambos devuelven los mismos dos veredictos, con
   el mismo motivo.

## No bloqueantes corregidos

3. El `CATALOGO_FALLBACK` embebido del detector principal conservaba para
   `abstract-factory` la condición "y varias familias de implementaciones",
   que ningún evaluador comprueba. El texto ahora coincide con el que sí mide.
4. El item del JSON llevaba dos URLs distintas (la del catálogo en disco en
   `conveniencia.url` y la del embebido arriba). Ahora manda la del catálogo.
5. El motivo del DTO decía "recibe 0 argumentos y 1 array(s)..." cuando el
   detonante era el array sin tipar. Ahora dice qué dispara el hallazgo.
6. La evidencia de la Tarea 4 quedó al día: los tres patches (incluido el de
   `7fc80a0`) y el README corregido (23 casos, la procedencia exacta de cada
   copia y por qué la instalada NO es idéntica a la de la rama: tiene además el
   trabajo ajeno sin commitear).

## Verificación de la ronda 2

- Suite del repo: **70/70** (unittest, sin pytest).
- Bats de la skill: **23/23** + suite existente **19/19**.
- Los 4 comandos de verificación del plan: **exit 0**, con su exit code en
  `verificacion.txt`.
- Escáneres: `red-team-fuzzer` 0 ALTO / 0 MEDIO; detector con semgrep local
  0 ALTO / 0 MEDIO.
- Deriva repo ↔ rutas desplegadas: **cero** (los catálogos difieren solo en
  `meta.generado`).
- El auditor avisa cuando el ranking es una muestra: con un detector recortado
  a 50 la matriz dice **"Command (muestra 50/317)"** y `truncado: true`; con el
  detector real dice **"Builder"** sobre los 317 hallazgos.

## Pendiente

- La revisión de **Codex** no pudo ejecutarse: el companion
  (`codex-companion.mjs`) fue bloqueado por el clasificador de permisos en auto
  mode ("Create Unsafe Agents"). El lanzador quedó en
  `/tmp/run-codex-review-refactoring-guru.sh` para correrlo fuera del modo
  automático.
- `confirmar` con Claude cuando haya cuota: la aprobación es **provisional**.
